# Research: sources/linux/drivers/md/Kconfig

## Purpose
This Kconfig file defines configuration for Linux MD RAID, bcache, and device-mapper block drivers under the top-level `MD` menu. It controls which storage stacking features are available and which dependencies they select.

## Important APIs/Data Structures
Major symbols include `MD`, `BLK_DEV_MD`, RAID personalities (`MD_LINEAR`, `MD_RAID0`, `MD_RAID1`, `MD_RAID10`, `MD_RAID456`), `MD_BITMAP`, `MD_CLUSTER`, `BCACHE` through a sourced Kconfig, and many `DM_*` target symbols. Several options select helper subsystems such as `RAID6_PQ`, async crypto/memory engines, `DM_BUFIO`, `DM_BIO_PRISON`, and persistent data.

## Control Flow
The file opens `menuconfig MD`, then all nested options are conditional on `if MD`. RAID options depend on `BLK_DEV_MD`; device-mapper options depend on `BLK_DEV_DM`; target-specific options add their own dependencies. External Kconfig files are sourced for bcache, persistent data, VDO, and pcache.

## Dependencies
The root depends on `BLOCK`. Individual targets depend on subsystem features such as `DLM`, `NET`, `CRYPTO`, `AUDIT`, `BLK_DEV_ZONED`, keyrings, and integrity support. The file also encodes module/built-in constraints, such as `MD_AUTODETECT` requiring `BLK_DEV_MD=y`.

## Integration Points
Selections made here drive `drivers/md/Makefile` object inclusion and expose features to userspace tools like mdadm, LVM2, cryptsetup, and bcache tooling. The bcache entry is integrated by `source "drivers/md/bcache/Kconfig"`.

## Risks
Many options use `select`, so enabling a target can pull in non-obvious dependencies. Built-in versus module state matters for boot-time assembly and root-device mappings. Deprecated options such as `MD_BITMAP_FILE` still remain visible and can affect maintenance scope.

## Test/Build Signals
Configuration tests should verify symbol visibility under `MD`, dependency hiding, and expected selected symbols. Build signals include the corresponding objects from `drivers/md/Makefile` being linked for enabled RAID/DM/bcache options.
