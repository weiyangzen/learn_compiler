# Research: sources/linux/init/version.c

## Purpose
`version.c` exposes kernel version/banner metadata and supports the early `hostname=` boot parameter. It also embeds build salt and LTO notes.

## Important APIs/Data Structures
`early_hostname()` copies a boot-provided hostname into `init_uts_ns.name.nodename` and warns on truncation. `linux_proc_banner` is the `/proc/version` format string. Weak declarations for `init_uts_ns` and `linux_banner` are followed by inclusion of `version-timestamp.c`, and `init_uts_ns` is exported with `EXPORT_SYMBOL_GPL`.

## Control Flow
During early parameter parsing, `hostname=` invokes `early_hostname()`. At build/link time, weak metadata placeholders are present before final generated timestamp definitions are included. At runtime, `/proc` and boot logging consume the resulting banner and namespace values.

## Dependencies
The file depends on generated compile metadata, UTS/proc namespace headers, build salt and LTO note helpers, printk, init parameter parsing, and `version-timestamp.c`.

## Integration Points
`start_kernel()` prints `linux_banner`. UTS namespace initialization and `/proc/version` formatting use the exported namespace and `linux_proc_banner`. Boot command-line parsing in `main.c` triggers `early_param("hostname", early_hostname)`.

## Risks
Hostname copying must preserve NUL termination and avoid silently overflowing the UTS nodename field. The include of `version-timestamp.c` is a deliberate build mechanism; moving it can change weak symbol behavior.

## Test/Build Signals
Booting with `hostname=<long value>` should produce truncation warning behavior. Normal boot logs and `/proc/version` output validate banner and compile metadata linkage.
