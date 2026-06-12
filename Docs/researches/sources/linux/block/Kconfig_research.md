# Research: sources/linux/block/Kconfig

## Purpose
This Kconfig file defines the block layer's top-level feature surface for the Linux kernel. It gates whether block support exists at all and then selects optional subsystems such as integrity, zoning, throttling, cgroup controllers, debugfs exposure, Opal support, and inline encryption.

## Important APIs/Data Structures
- `menuconfig BLOCK` is the root switch; it defaults to `y` and selects `FS_IOMAP` and `SBITMAP`.
- Feature symbols such as `BLK_DEV_INTEGRITY`, `BLK_DEV_ZONED`, `BLK_DEV_THROTTLING`, `BLK_WBT`, `BLK_CGROUP_IOCOST`, `BLK_CGROUP_IOPRIO`, `BLK_DEBUG_FS`, `BLK_SED_OPAL`, and `BLK_INLINE_ENCRYPTION`.
- Internal plumbing booleans like `BLK_RQ_ALLOC_TIME`, `BLK_CGROUP_RWSTAT`, `BLK_MQ_STACKING`, and `BLOCK_HOLDER_DEPRECATED`.
- Inclusion hooks: `source "block/partitions/Kconfig"` and `source "block/Kconfig.iosched"`.

## Control Flow
Kconfig evaluation is declarative:
- If `BLOCK` is disabled, the entire nested block-layer feature menu disappears.
- Individual options express dependencies (`depends on`) and automatic requirements (`select`), causing related code to compile in when a feature is enabled.
- Some symbols are user-facing toggles while others are hidden implementation switches used by Makefiles and C code.

## Dependencies
- Depends on global kernel Kconfig symbols such as `EXPERT`, `BLK_CGROUP`, `NVME_FC`, `DEBUG_FS`, `KEYS`, `PM`, and crypto options.
- Pulls in block submenus from partitioning and I/O scheduler configuration files.
- Its symbols drive object inclusion in `sources/linux/block/Makefile` and conditional compilation across block-layer sources.

## Integration Points
- This file is the contract between kernel configuration tooling and the block subsystem build.
- The symbols here directly control whether files like `blk-throttle.o`, `blk-crypto.o`, or BFQ cgroup support are built.
- The help text documents behavioral guarantees, such as `bdev_allow_write_mounted` overriding `BLK_DEV_WRITE_MOUNTED`.

## Risks
- Hidden booleans can make feature relationships non-obvious; changing them without understanding Makefile consumers can break builds.
- `select` chains may force in low-level dependencies unexpectedly, so configuration changes can have cross-subsystem impact.
- Some options expose risky runtime behavior, such as allowing writes to mounted block devices.

## Test/Build Signals
- `make menuconfig`/`oldconfig` behavior and visibility of symbols are the first validation signals.
- Build-time confirmation comes from the expected object files appearing or disappearing via `CONFIG_*` in `block/Makefile`.
- Runtime signals depend on the feature: debugfs entries, cgroup files, crypto paths, or writeback throttling behavior.
