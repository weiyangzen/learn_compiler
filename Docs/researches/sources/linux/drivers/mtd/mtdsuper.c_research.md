# Research: sources/linux/drivers/mtd/mtdsuper.c

## Purpose

This file provides common superblock acquisition and teardown helpers for filesystems mounted directly on MTD devices. It translates mount sources such as `mtd:<name>`, `mtdN`, and legacy `/dev/mtdblockN` paths into `struct mtd_info` references and binds them to VFS superblocks.

## Important APIs/Data Structures

- `get_tree_mtd` is the exported mount helper used by MTD-backed filesystems during `fs_context` setup.
- `kill_mtd_super` is the exported teardown helper that shuts down the superblock and drops the MTD reference.
- `mtd_get_sb` wraps `sget_dev`, fills `sb->s_mtd`, assigns `sb->s_bdi`, calls the filesystem `fill_super`, and sets `SB_ACTIVE`.
- `mtd_get_sb_by_nr` resolves an MTD device by number with `get_mtd_device`.
- `fc->source`, `fc->root`, `sb->s_mtd`, and `sb->s_bdi` are the important VFS-facing fields.

## Control Flow

- `get_tree_mtd` first rejects missing mount sources.
- If the source begins with `mtd:`, it resolves the remaining string with `get_mtd_device_nm` and passes the result to `mtd_get_sb`.
- If the source begins with `mtd` followed by digits, it parses the number and calls `mtd_get_sb_by_nr`.
- With `CONFIG_BLOCK`, it falls back to `lookup_bdev`; if the resolved major is `MTD_BLOCK_MAJOR`, the block minor is treated as the MTD number.
- `mtd_get_sb` reuses an existing superblock when `sb->s_root` is already present, otherwise it initializes a fresh superblock and transfers ownership of the MTD reference to `sb->s_mtd`.
- `kill_mtd_super` calls `generic_shutdown_super`, then `put_mtd_device` and clears `sb->s_mtd`.

## Dependencies

- Depends on VFS/fs-context helpers including `sget_dev`, `generic_shutdown_super`, `dget`, `errorf`, and `invalf`.
- Uses MTD core reference APIs `get_mtd_device`, `get_mtd_device_nm`, and `put_mtd_device`.
- Uses `mtd_bdi` from the MTD core and `MTD_BLOCK_MAJOR` for legacy block-device compatibility.
- The block-device fallback depends on `CONFIG_BLOCK` and `lookup_bdev`.

## Integration Points

- MTD filesystems call `get_tree_mtd(fc, fill_super)` from their `get_tree` implementation and call `kill_mtd_super` from their superblock operations.
- The helper keeps block-device support optional by supporting direct `mtd:<name>` and `mtdN` sources.
- The VFS superblock key is `MKDEV(MTD_BLOCK_MAJOR, mtd->index)`, preserving one active superblock per MTD index.

## Risks

- Filesystems must use `kill_mtd_super`; otherwise the MTD reference taken during mount can leak.
- Legacy `/dev/mtdblockN` parsing is only available with block support and intentionally does not use the block device contents.
- `mtd_get_sb` drops the MTD reference only on the already-mounted path; fresh superblocks transfer it to `sb->s_mtd`, so error-path ownership must remain exact.
- Source parsing is intentionally narrow; malformed `mtd` prefixes fall through to the block lookup or return `-EINVAL`.

## Test/Build Signals

- Build signal: exported symbols `get_tree_mtd` and `kill_mtd_super` should be available to MTD filesystem modules.
- Mount signal: mounting by `mtd:<name>` and `mtdN` should both produce a superblock with `sb->s_mtd` set.
- Legacy signal: with `CONFIG_BLOCK`, mounting `/dev/mtdblockN` should resolve to the same MTD index.
- Teardown signal: unmount should call `kill_mtd_super` and release the MTD device reference without stale `sb->s_mtd`.
