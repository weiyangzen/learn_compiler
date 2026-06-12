# Research: sources/linux/fs/btrfs/super.h

## Purpose

`super.h` exposes the small Btrfs superblock-facing helper interface used outside `super.c`. It declares option validation, sync, subvolume name lookup, free-space-cache mount-setting derivation, and inline helpers for converting a VFS superblock to `btrfs_fs_info` and toggling read-only state consistently.

## Important APIs and Data Structures

- `btrfs_check_options()` validates parsed mount option bits against the current filesystem and desired superblock flags.
- `btrfs_sync_fs()` is the exported sync callback used by the VFS operation table and other Btrfs code that needs filesystem-level sync semantics.
- `btrfs_get_subvol_name_from_objectid()` returns an allocated path string for a subvolume objectid or an error pointer.
- `btrfs_set_free_space_cache_settings()` initializes mount option bits from on-disk free-space-cache state and environment constraints.
- `btrfs_sb()` casts `super_block->s_fs_info` to `struct btrfs_fs_info`.
- `btrfs_set_sb_rdonly()` sets `SB_RDONLY` and the Btrfs `BTRFS_FS_STATE_RO` bit.
- `btrfs_clear_sb_rdonly()` clears both the VFS read-only flag and Btrfs read-only state bit.

## Control Flow

Mount and remount code parse options into a context, then call `btrfs_check_options()` before applying them. During open, Btrfs calls `btrfs_set_free_space_cache_settings()` after basic mount options and on-disk features are known.

VFS code reaches filesystem sync through `btrfs_sync_fs()`. Subvolume display and selection paths call `btrfs_get_subvol_name_from_objectid()` when an objectid needs to be translated into a mountable path.

Read-only transitions use `btrfs_set_sb_rdonly()` and `btrfs_clear_sb_rdonly()` so VFS state and Btrfs internal state move together.

## Dependencies

The header includes Linux types and VFS filesystem definitions plus Btrfs `fs.h` for `struct btrfs_fs_info` state bits. It forward declares `struct super_block` and `struct btrfs_fs_info`, and relies on `SB_RDONLY`, `BTRFS_FS_STATE_RO`, and `set_bit()`/`clear_bit()` visibility through included kernel headers.

## Integration Points

- `super.c` implements all non-inline declarations.
- Remount code uses the read-only inline helpers to coordinate `sb->s_flags` and `fs_info->fs_state`.
- Other Btrfs files can use `btrfs_sb()` as the common conversion from VFS superblock to filesystem-private state.
- Mount option validation and free-space-cache initialization connect mount parsing to disk-format and zoned-mode constraints.

## Risks

- Directly setting or clearing `SB_RDONLY` without these helpers can leave `BTRFS_FS_STATE_RO` inconsistent with VFS state.
- `btrfs_sb()` assumes `s_fs_info` is a fully initialized `btrfs_fs_info`; using it on provisional or non-Btrfs superblocks is invalid.
- `btrfs_get_subvol_name_from_objectid()` returns allocated memory or an error pointer, so callers must handle both ownership and `IS_ERR()` checks.
- `btrfs_check_options()` takes a mutable mount option pointer, so validation may also normalize options through helper paths in the implementation.

## Test/Build Signals

- Remount tests should verify both VFS read-only state and `BTRFS_FS_STATE_RO` change together.
- Mount validation tests should call through the declared option checker for read-only-only rescue flags and free-space-cache constraints.
- Subvolume show-options tests should cover successful allocated names and error-pointer handling.
- Header build coverage should include translation units that only need the inline `btrfs_sb()` and read-only helpers, confirming forward declarations remain sufficient.
