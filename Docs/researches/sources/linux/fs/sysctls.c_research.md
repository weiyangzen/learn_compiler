# Research: sources/linux/fs/sysctls.c

## Purpose
`sysctls.c` registers shared `/proc/sys/fs` sysctls that are used by multiple filesystems. In this subset it exposes overflow UID and GID controls for legacy ID translation behavior.

## Important APIs/data structures
The main data structure is the static `fs_shared_sysctls[]` table. It defines `overflowuid` backed by `fs_overflowuid` and `overflowgid` backed by `fs_overflowgid`. Both entries use mode `0644`, `proc_dointvec_minmax`, `SYSCTL_ZERO` as the minimum, and `SYSCTL_MAXOLDUID` as the maximum.

## Control flow
At early boot, `early_initcall(init_fs_sysctls)` invokes `init_fs_sysctls()`. That function calls `register_sysctl_init("fs", fs_shared_sysctls)` and returns success. After registration, procfs/sysctl infrastructure owns dispatching reads and writes to the integer handlers.

## Dependencies
The file depends on sysctl infrastructure from `<linux/sysctl.h>`, initcall support from `<linux/init.h>`, and global `fs_overflowuid` / `fs_overflowgid` declarations provided elsewhere in the kernel.

## Integration points
The integration surface is `/proc/sys/fs/overflowuid` and `/proc/sys/fs/overflowgid`. Filesystem and ID-mapping code that needs a fallback UID/GID observes the global variables updated through these sysctl entries.

## Risks
The implementation is small, but the values are global policy knobs. Incorrect bounds would allow invalid legacy IDs. Registration must happen early enough for filesystems that consult these values during boot.

## Test/build signals
Build signals come from proc/sysctl-enabled kernel builds. Runtime validation is simple: the two files should appear under `/proc/sys/fs`, accept values in range, reject out-of-range values, and update the backing globals.
