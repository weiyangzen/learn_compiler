# Research: sources/linux/fs/ocfs2/Kconfig

## Purpose
`Kconfig` defines the OCFS2 build-time configuration menu. It controls whether the core filesystem, kernelspace clustering, userspace clustering, statistics, mask logging, and expensive debug checks are built.

## Important APIs/Data Structures
- `config OCFS2_FS` is the main tristate option for OCFS2 support.
- `config OCFS2_FS_O2CB` enables the O2CB kernelspace clustering stack.
- `config OCFS2_FS_USERSPACE_CLUSTER` enables use of userspace clustering with DLM.
- `config OCFS2_FS_STATS` enables debugfs statistics.
- `config OCFS2_DEBUG_MASKLOG` enables OCFS2 mask logging.
- `config OCFS2_DEBUG_FS` enables expensive debug consistency checks.

## Control Flow
Kconfig control flow is dependency driven. Enabling `OCFS2_FS` selects required subsystems such as buffer heads, JBD2, CRC32, quota support, POSIX ACL support, and legacy direct I/O. The clustering options depend on `OCFS2_FS`; the userspace stack also depends on `DLM`. Debug/statistics options are conditionally visible based on filesystem and debugfs availability.

## Dependencies
The main filesystem depends on `INET`, `SYSFS`, and `CONFIGFS_FS`. It selects `BUFFER_HEAD`, `JBD2`, `CRC32`, `QUOTA`, `QUOTA_TREE`, `FS_POSIX_ACL`, and `LEGACY_DIRECT_IO`. Statistics additionally depend on `DEBUG_FS`.

## Integration Points
- The options here drive object selection in `sources/linux/fs/ocfs2/Makefile`.
- `FS_POSIX_ACL` selection makes ACL code such as `acl.c` part of the expected OCFS2 feature set.
- The clustering choices determine whether O2CB, userspace stack glue, and DLM-related directories are compiled.

## Risks
- Because `OCFS2_FS` selects several subsystems, configuration changes can widen the kernel build surface.
- Both clustering methods default to `y` when available, so builds may include more stack glue than a minimal deployment needs.
- Debug mask logging defaults to `y`, increasing code size as documented.
- Expensive debug checks are intentionally off by default due to performance cost.

## Test/Build Signals
- Build matrix should cover `OCFS2_FS=m/y`, O2CB on/off, userspace clustering on/off, stats with debugfs, and expensive debug checks.
- Configuration tests should verify dependencies hide or expose options correctly.
- ACL-related OCFS2 builds should be expected because `FS_POSIX_ACL` is selected by the main option.
