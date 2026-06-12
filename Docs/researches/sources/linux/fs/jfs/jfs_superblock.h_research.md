# Research: sources/linux/fs/jfs/jfs_superblock.h

## Purpose

`jfs_superblock.h` defines the on-disk JFS aggregate superblock layout and declares mount, unmount, superblock update, extension, and global JFS thread symbols. It is the shared ABI for reading and writing filesystem identity, geometry, state, log location, fsck workspace, UUIDs, and labels.

## Important APIs/Data Structures

- Constants: `JFS_MAGIC`, `JFS_VERSION`, and `LV_NAME_SIZE`.
- `struct jfs_superblock` contains magic/version, aggregate size, logical and physical block sizes, allocation group size, flags, mount/recovery state, compression flag, secondary inode map/table descriptors, external or inline log descriptors, fsck workspace descriptors, timestamp, fsck log metadata, legacy volume name, extendfs fields, filesystem UUID, label, and log UUID.
- Exported declarations: `readSuper()`, `updateSuper()`, `jfs_error()`, `jfs_mount()`, `jfs_mount_rw()`, `jfs_umount()`, `jfs_umount_rw()`, `jfs_extendfs()`, `jfsIOthread`, and `jfsSyncThread`.

## Control Flow

The header itself contains no executable control flow, but its structure is consumed by mount and update paths. `readSuper()` reads a `struct jfs_superblock` from the primary or secondary location. `chkSuper()` validates and imports its fields into `struct jfs_sb_info`. `updateSuper()` mutates `s_state`, records journal device/serial on mount, and updates DASD flags on clean unmount. Extension code outside this subset uses `s_xsize`, `s_xfsckpxd`, and `s_xlogpxd` when `FM_EXTENDFS` state is active.

## Dependencies

The header uses Linux UUID types and JFS extent/time types (`pxd_t`, `timestruc_t`) supplied by earlier JFS includes. It references Linux `struct super_block`, `struct buffer_head`, and `struct task_struct`.

## Integration Points

- `jfs_mount.c` reads, validates, and writes fields in this structure.
- `jfs_umount.c` calls `updateSuper()` to mark clean state.
- `jfs_logmgr.c` relies on superblock log descriptors and serial fields imported into `JFS_SBI`.
- Block/inode map and fsck-related code use the secondary AIM/AIT and fsck workspace descriptors.

## Risks

- This is an on-disk format; field order, size, endian type, and padding must not change without format migration.
- `LV_NAME_SIZE` is constrained by OS/2 boot-sector compatibility.
- State and flag fields gate recovery safety. Incorrect writes to `s_state` can skip required log replay or fsck.
- The header assumes `pxd_t` and `timestruc_t` are already visible where included.

## Test/Build Signals

- Superblock parsing tests should validate endian conversion, magic/version rejection, state limits, and inline/external log descriptor import.
- Mount/unmount integration should confirm `s_logdev`, `s_logserial`, and clean/mounted states are updated as expected.
- Cross-architecture build checks should watch structure layout and padding assumptions.
