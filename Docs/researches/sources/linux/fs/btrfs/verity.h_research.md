# Research: sources/linux/fs/btrfs/verity.h

## Purpose

`verity.h` declares Btrfs' fs-verity integration points and provides disabled-configuration stubs. It exposes the fs-verity operations table and helpers for dropping stored verity metadata and reading verity descriptors when `CONFIG_FS_VERITY` is enabled.

## Important APIs and Data Structures

- `btrfs_verityops` is the `struct fsverity_operations` instance used by the VFS fs-verity layer.
- `btrfs_drop_verity_items()` removes Btrfs-stored descriptor and Merkle items for an inode.
- `btrfs_get_verity_descriptor()` reads or sizes the fs-verity descriptor for an inode.
- When `CONFIG_FS_VERITY` is disabled, `btrfs_drop_verity_items()` is an inline no-op returning `0`, and `btrfs_get_verity_descriptor()` returns `-EPERM`.

The header forward-declares `struct inode` and `struct btrfs_inode`, and includes `<linux/fsverity.h>` only for enabled builds.

## Control Flow

Enabled builds compile the real declarations and link to `verity.c`. Disabled builds compile callers against inline stubs, allowing generic Btrfs code to call cleanup or descriptor helpers without carrying fs-verity-specific conditionals at every call site.

## Dependencies

The enabled branch depends on Linux fs-verity types. The disabled branch includes `<linux/errno.h>` for `-EPERM`. Both branches depend on Btrfs inode and VFS inode types by pointer only.

## Integration Points

- Btrfs superblock/inode setup can reference `btrfs_verityops` when advertising fs-verity support.
- Inode cleanup or rollback paths can call `btrfs_drop_verity_items()` regardless of the build option.
- Descriptor query paths can call `btrfs_get_verity_descriptor()` and receive either real data or `-EPERM` in disabled builds.

## Risks

- Callers must expect `-EPERM` from descriptor reads when fs-verity support is not built.
- Code that relies on `btrfs_verityops` must be guarded by `CONFIG_FS_VERITY`; the symbol is only declared in the enabled branch.
- The no-op drop stub is correct only because verity items should not be created when fs-verity is disabled.

## Test/Build Signals

- Build coverage should include both `CONFIG_FS_VERITY=y` and disabled configurations.
- Enabled tests should confirm the operations table links to the real Btrfs verity implementation.
- Disabled tests should verify callers compile with the stubs and descriptor requests fail with `-EPERM`.
