# Research: sources/linux/fs/ntfs/sysctl.h

## Purpose
This header provides the compile-time interface for optional NTFS debug sysctl support. It allows common code to call `ntfs_sysctl()` regardless of whether debug sysctl support is compiled in.

## Important APIs/Data Structures
The only API is `ntfs_sysctl(int add)`. With `DEBUG` and `CONFIG_SYSCTL`, it is declared as an external function implemented in `sysctl.c`. Otherwise, the header supplies a static inline stub that returns success.

## Control Flow
There is no runtime control flow beyond the stub. The preprocessor selects either the real declaration or the no-op implementation, so callers can keep a single init/exit path.

## Dependencies
The header has no external includes and is guarded by `_LINUX_NTFS_SYSCTL_H`. It depends only on build symbols `DEBUG` and `CONFIG_SYSCTL`.

## Integration Points
`super.c` includes this header and calls `ntfs_sysctl(1)` during module initialization and `ntfs_sysctl(0)` during module exit or rollback. The stub keeps those call sites valid in configurations without the sysctl implementation.

## Risks
The stub masks the absence of debug sysctl support by returning success, which is intentional but means tests must inspect build configuration before expecting a proc entry. Any future caller that relies on side effects must account for the no-op implementation.

## Test/Build Signals
Build matrix coverage should confirm there are no unresolved symbols when `DEBUG` or `CONFIG_SYSCTL` is disabled. A debug+sysctl build should link against `sysctl.c`, while all other builds should inline the stub.
