# Research: sources/linux/fs/coda/sysctl.c

## Purpose
This file registers Coda runtime sysctl knobs under `coda`. They tune upcall timeout behavior, signal hardness, and fake statfs behavior.

## Important APIs/Data Structures
- `coda_table` defines `timeout`, `hard`, and `fake_statfs` entries.
- `fs_table_header` stores the registration handle for cleanup.
- The sysctls point at globals declared in Coda internals: `coda_timeout`, `coda_hard`, and `coda_fake_statfs`.

## Control Flow
`coda_sysctl_init()` registers the table once if no header is present. `coda_sysctl_clean()` unregisters the table and clears the header when the module exits or initialization unwinds.

## Dependencies
It depends on Linux sysctl support and `coda_int.h` for the tunable globals.

## Integration Points
`psdev.c` calls this during pseudo-device initialization and module teardown. `upcall.c` consumes `coda_timeout` and `coda_hard` when deciding whether synchronous upcalls can be interrupted by signals.

## Risks
The `timeout` entry uses `sizeof(int)` even though `coda_timeout` is an `unsigned long` in `psdev.c`; this mirrors existing code but is a type-size hazard if modified. Sysctl lifecycle must match module lifecycle to avoid stale table pointers.

## Test/Build Signals
Build with Coda and sysctl support. Runtime checks include presence of `/proc/sys/coda/timeout`, `/proc/sys/coda/hard`, and `/proc/sys/coda/fake_statfs`, successful writes with expected permission modes, and cleanup after module removal.
