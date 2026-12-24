# Configuration

csharpDialog has **no configuration file**. Every dialog is configured entirely by its
command line and, while running, by its command file. The one setting is the policy value
`AuthorisationKey`, which decides whether a dialog is shown at all, not how it is drawn.

What follows is the complete set of paths, registry keys and environment variables the code
does read or write, plus the built-in defaults, so you know what to inspect and what to
clean up.

## Authorisation key

When policy sets `HKLM\SOFTWARE\Policies\csharpDialog\AuthorisationKey` to the lower-case hex
SHA-256 of a key, a dialog is shown only to a caller that supplies that key, in the
`DIALOG_AUTH_KEY` environment variable or with `--key`. The environment variable wins when
both are present. Any other launch shows nothing, prints `Key authorisation required` to
stderr and exits 30. The key is trimmed before hashing. The same value under `HKCU` or under
`SOFTWARE\csharpDialog` is ignored, and `--key` is removed from the arguments before they are
logged.

An ADMX template that writes the value is in `resources/` in the repository
(`csharpDialog.admx` and `en-US/csharpDialog.adml`). It was added after the latest release,
v2026.10.13.0004, so take it from the `main` branch.

## Paths

### Written by csharpDialog

| Path | Purpose |
|---|---|
| `%ProgramData%\ManagedNotifications\logs\csharpdialog.log` | Diagnostic log. Rolls at 5 MB, five generations kept as `.1` … `.5` (`.1` is newest) |
| `%ProgramData%\ManagedUtilities\logs\csharpdialog.log` | Legacy log location. On first write, a new build moves this file and its rotated generations to the current location so history survives the upgrade |
| `%ProgramData%\csharpDialog\IconCache\` | Icon download cache. Filenames are the first 16 hex characters of the URL's SHA-256 plus the original extension. Entries expire after 30 days by default |
| The `--commandfile` path | Created with a two-line comment header if absent, along with any missing parent directories |
| `%ProgramData%\ManagedInstalls\first_run_completed` | Timestamp marker, written only when a `--firstrun`/`--autolaunch` dialog closes and the directory already exists |

The log location is deliberately `ManagedNotifications` rather than the `ManagedUtilities`
root used by sibling tools; the dialog tools own their own root.

The install script locks down `%ProgramData%\ManagedNotifications`: SYSTEM and
Administrators have full control, Users can only read, and inheritance is off. Users can write
only in `logs`. A standard-user script cannot create a command file or folder elsewhere under
that root, so put command files under `%TEMP%`.

### Read by csharpDialog

These are Cimian client paths, resolved from the standard folders rather than hardcoded
drive letters. They matter only when `--cimian`, `--firstrun` or `--autolaunch` is used.

| Path | Purpose |
|---|---|
| `%ProgramData%\ManagedInstalls\reports\run.log` | Primary log tailed by the Cimian monitor. The client truncates it at the start of each run, so it only ever holds the current run |
| `%ProgramData%\ManagedInstalls\logs\<yyyy-MM-dd>\<HHmm>\run.log` | Fallback looked for when the report log is absent. Current Cimian builds do not write it, so the fallback finds nothing |
| `%ProgramData%\ManagedInstalls\manifests\*.yaml` | Scanned for `managed_installs:` lists to seed the dialog's list rows |
| `%ProgramData%\ManagedInstalls\icons\` | Cimian's icon cache. Checked first when resolving an icon reference by basename |
| `%ProgramData%\ManagedInstalls\.cimian.bootstrap` | Present for the life of a bootstrap run; one of the first-run indicators |
| `%ProgramFiles%\Cimian\managedsoftwareupdate.exe` | The monitor tries to start it if no `managedsoftwareupdate` process is running, but it cannot currently do so and only attaches to one already running |
| `%USERPROFILE%\ntuser.dat` | Creation time is used as the profile-age first-run signal |
| `%USERPROFILE%` | The folder's creation time is a second profile-age signal |
| `C:\Windows\System32\ESP_in_progress`, `C:\ProgramData\Microsoft\Windows\AppRepository\ESP` | Enrollment Status Page markers, used as first-run signals |

## Registry

### Read

| Key | Value | Used for |
|---|---|---|
| `HKLM\SOFTWARE\Policies\csharpDialog` | `AuthorisationKey` | The authorisation key hash, read from the 64-bit view. See [Authorisation key](#authorisation-key) |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize` | `AppsUseLightTheme` | Dark mode. `0` means dark; anything else, or an unreadable key, means light |

The source also has registry checks for first-run and device join state, but they are not
compiled into the current build. The join status is therefore always `Unknown`.

### Written

csharpDialog writes nothing to the registry in the current build. A first-run dialog records
completion only in the `first_run_completed` file.

The installer on `main` writes no `HKLM\Software\csharpDialog` key. The MSI in the latest
release, v2026.10.13.0004, still writes one with `InstallPath` and `Version`, which nothing
reads.

## Environment variables

`dialog.exe` reads one environment variable:

| Variable | Meaning |
|---|---|
| `DIALOG_AUTH_KEY` | The [authorisation key](#authorisation-key), preferred over `--key` |

Two more are read by the build script:

| Variable | Used by | Meaning |
|---|---|---|
| `SIGNING_CERT_CN` | `build.ps1` | Subject name passed to `signtool /n`. Falls back to a placeholder that will fail to match a certificate |
| `SIGNTOOL_PATH` / `SIGNTOOL` | `build.ps1` | Path to `signtool.exe`, or to the directory containing it, when it is not on PATH |

## Defaults

The values a dialog starts with when the corresponding flag is not given:

| Setting | Default | Where it comes from |
|---|---|---|
| Title | empty | Configuration default. The window then shows its built-in placeholder text |
| Message | empty | Configuration default. The window then shows its built-in placeholder text |
| Button 1 text | `OK` | Added automatically when no button flag is present |
| Window width | 500 px | Model default 450 px, raised to the window's minimum |
| Window height | 400 px | Model default 280 px, raised to the window's minimum |
| Minimum size | 500 × 400 px | The window's XAML |
| Fullscreen host cap | 850 × 1200 px | The overlay's XAML |
| Progress maximum | 100 | Fixed in the window's XAML; `--progress-max` does not change it |
| Progress bar visible | no | Turned on by `--progress`, `--progresstext` or `--firstrun` |
| List visible | no | Turned on by `--listitem` or `--firstrun` |
| Timeout | none | Dialog waits indefinitely |
| Topmost | off | The overlay used by `--fullscreen`/`--kiosk` is always topmost |
| Theme | follows the system light/dark setting | Registry, above |
| Background / text colour, font | `#f8f9fa` / `#2c3e50`, Segoe UI 14 | Configuration defaults; not applied by `dialog.exe` |
| Icon cache expiry | 30 days | `IconCacheService` constructor default |
| Icon download timeout | 10 s | `IconCacheService` |
| Command-file debounce | 100 ms | `CommandFileMonitor` |
| Cimian log poll | 2 s timer plus a 500 ms change debounce | `CimianMonitor` |

## The JSON configuration model

The source contains a full JSON dialog schema — `title`, `message`, `buttons[]`,
`progress`, `listItems[]`, `styling`, `behavior`, and a multi-step `workflow` — with a
parser and a validator. **It is not reachable.** No CLI flag loads it, and the window's
`config:` command handler returns false without doing anything.

Treat it as an unfinished feature, not as configuration. If you are looking for the
swiftDialog `--jsonfile` equivalent, it does not exist yet; build the command line, or
generate a command file, from your script instead.

The same applies to the four built-in themes (`corporate`, `dark`, `modern`,
`enterprise`) and the `setstyle` styling layer: they are implemented in the core library
but no command or flag routes to them, and `setstyle` is not even in the command parser's
accepted verb list.
