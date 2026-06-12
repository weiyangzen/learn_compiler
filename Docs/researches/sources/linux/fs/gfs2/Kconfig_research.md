# Research: sources/linux/fs/gfs2/Kconfig

## Purpose
Defines configuration options for building the GFS2 cluster filesystem and its optional DLM locking support.

## Important APIs and Data Structures
- `CONFIG_GFS2_FS` is a tristate option labeled `GFS2 file system support`.
- `CONFIG_GFS2_FS_LOCKING_DLM` is a bool option labeled `GFS2 DLM locking`.
- The base option selects `BUFFER_HEAD`, `FS_POSIX_ACL`, `CRC32`, `QUOTACTL`, and `FS_IOMAP`.

## Control Flow
Kconfig exposes the base GFS2 filesystem option first. If GFS2 is not disabled and networking/configfs/sysfs/DLM constraints are satisfied, the DLM locking option becomes available. The help text notes that local `nolock` support is built in, while clustered operation requires the DLM option.

## Dependencies
The base option relies on selected buffer-head, ACL, CRC32, quota, and iomap infrastructure. DLM locking depends on `NET`, `INET`, `CONFIGFS_FS`, `SYSFS`, and either built-in DLM or DLM built compatibly with GFS2.

## Integration Points
The symbols drive `fs/gfs2/Makefile`: `CONFIG_GFS2_FS` builds the main `gfs2` object, and `CONFIG_GFS2_FS_LOCKING_DLM` adds `lock_dlm.o`.

## Risks
Cluster users can build GFS2 without DLM and then only have local/nolock behavior. The DLM dependency expression must keep built-in/module combinations linkable; mismatches would create missing lock-module symbols.

## Test and Build Signals
Configuration signals include visibility of both options under filesystem configuration. Build signals are creation of the `gfs2` module or built-in object and conditional inclusion of DLM locking code when selected.
