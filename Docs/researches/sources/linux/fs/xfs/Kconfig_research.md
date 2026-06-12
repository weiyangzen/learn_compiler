# Research: sources/linux/fs/xfs/Kconfig

## Purpose
`fs/xfs/Kconfig` defines the kernel configuration surface for XFS. It controls whether XFS is built, which deprecated formats remain mountable, and which optional subsystems such as quotas, ACLs, realtime volumes, online scrub, online repair, debug checks, and internal infrastructure are compiled.

## Important APIs/data structures
- `config XFS_FS` is the main tristate and selects core dependencies: `EXPORTFS`, `CRC32`, and `FS_IOMAP`, while depending on `BLOCK`.
- Format compatibility toggles include `XFS_SUPPORT_V4` for deprecated `crc=0` filesystems and `XFS_SUPPORT_ASCII_CI` for deprecated ASCII case-insensitive filesystems.
- Feature toggles include `XFS_QUOTA`, `XFS_POSIX_ACL`, `XFS_RT`, `XFS_ONLINE_SCRUB`, `XFS_ONLINE_SCRUB_STATS`, and `XFS_ONLINE_REPAIR`.
- Internal support toggles include `XFS_DRAIN_INTENTS`, `XFS_LIVE_HOOKS`, `XFS_MEMORY_BUFS`, and `XFS_BTREE_IN_MEM`.
- Diagnostics toggles include `XFS_WARN`, `XFS_DEBUG`, `XFS_DEBUG_EXPENSIVE`, and `XFS_ASSERT_FATAL`.

## Control flow
Kconfig dependency flow starts from `XFS_FS`; every visible XFS feature depends directly or indirectly on it. Online scrub selects live hooks, drain intents, and memory buffers; online repair depends on scrub and selects in-memory btree support. Realtime support defaults to `BLK_DEV_ZONED`, making zoned-device support naturally pull in the realtime subvolume code. Debug options layer on top of `XFS_DEBUG`, with fatal assertions defaulting to enabled only when debug is enabled.

## Dependencies
The file depends on the broader kernel Kconfig symbols for block devices, debugfs, tmpfs/shmem, POSIX ACL support, quota control, jump labels, and DAX/memory-failure integration via the Makefile. It does not include C headers, but its symbols drive the conditional compilation in `fs/xfs/Makefile` and many `#ifdef CONFIG_XFS_*` regions.

## Integration points
The Makefile consumes these symbols to include or exclude object files. User-visible choices here also affect mount compatibility: disabling deprecated v4 or ASCII-CI support intentionally rejects older filesystem formats. Scrub and repair choices determine which ioctl-driven online maintenance capabilities are present in the final kernel.

## Risks
The compatibility toggles intentionally remove attack surface but can strand old filesystems if distributions disable them. `XFS_ONLINE_REPAIR` has a broader dependency footprint and requires specific on-disk metadata to repair safely. Debug options can materially change performance and assertion behavior, so enabling them in production can cause large slowdowns or fatal BUG behavior.

## Test/build signals
Build testing should cover `XFS_FS=y`, `XFS_FS=m`, and feature matrices for quota, ACL, realtime, scrub, repair, and debug. Compatibility testing should verify expected mount acceptance or rejection for v4 and ASCII-CI filesystems. Scrub/repair configs should be paired with xfs_scrub ioctl tests and kernel builds that include `TMPFS`, `SHMEM`, and `DEBUG_FS` when stats are enabled.
