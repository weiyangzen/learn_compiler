# Research: sources/linux/fs/proc/version.c

## Purpose
Creates `/proc/version`, exposing the kernel version banner.

## Important APIs/data structures
`version_proc_show()` writes `linux_proc_banner` with `utsname()->sysname`, `utsname()->release`, and `utsname()->version`. `version_proc_ops` defines a permanent read-iter proc entry.

## Control flow
On read, `single_open()` invokes the show callback once, which formats the banner from the current UTS namespace values. Initialization registers `/proc/version` at `fs_initcall`.

## Dependencies
Depends on UTS namespace name access, generated kernel banner data, procfs, seq_file, and internal proc permanence helpers.

## Integration points
Installed as a root proc entry. Userspace tools read it for kernel release/build metadata, and UTS namespaces can affect the sysname/release/version strings exposed.

## Risks
The output is userspace-visible and historically parsed. It exposes build/version metadata. Formatting must stay aligned with `linux_proc_banner` expectations.

## Test/build signals
Runtime signals include a readable `/proc/version`, content matching UTS `sysname`, `release`, and `version`, and successful single-open/read-iter behavior.
