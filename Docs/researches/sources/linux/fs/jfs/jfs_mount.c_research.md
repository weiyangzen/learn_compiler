# Research: sources/linux/fs/jfs/jfs_mount.c

## Purpose

`jfs_mount.c` performs JFS aggregate/fileset mount setup. It validates and imports the on-disk superblock, opens special inodes for aggregate and fileset maps, mounts block and inode maps, completes read-write mount by opening the journal and marking the filesystem mounted, and writes a journal MOUNT record.

## Important APIs/Data Structures

- Public APIs: `jfs_mount()`, `jfs_mount_rw()`, `updateSuper()`, and `readSuper()`.
- Static helpers: `chkSuper()` validates the on-disk `struct jfs_superblock`; `logMOUNT()` emits a `LOG_MOUNT` record.
- Key `struct jfs_sb_info` fields populated here include `state`, `mntflag`, `bsize`, `l2bsize`, `nbperpage`, `l2nbperpage`, `l2niperblk`, `uuid`, `logpxd`, `logdev`, `loguuid`, `fsckpxd`, `ait2`, `ipaimap`, `ipaimap2`, `ipimap`, and `ipbmap`.

## Control Flow

`jfs_mount()` first calls `chkSuper()` to read and validate the primary or secondary superblock. It then reads special inodes in dependency order: aggregate inode allocation map (`AGGREGATE_I`), aggregate block map (`BMAP_I`), optional secondary aggregate inode allocation map, and fileset inode allocation map (`FILESYSTEM_I`). Each special inode is mounted with `diMount()` or `dbMount()`, stored in `sbi`, and unwound in reverse order on error.

`chkSuper()` verifies `JFS_MAGIC`, version, 4 KiB JFS block size, state cleanliness for read-write mounts, secondary AIM/AIT descriptor consistency, log mode, and corruption indicators such as bad log2 block size, nonzero padding, or invalid state. It imports log device or inline log descriptor information into `sbi`.

`jfs_mount_rw()` handles the read-write phase or read-only to read-write remount. For remount, it revalidates a clean superblock, truncates map inode pages so fsck updates are reread, and remounts inode and block maps. It then calls `lmLogOpen()`, calls `updateSuper(sb, FM_MOUNT)`, and writes a journal mount barrier through `logMOUNT()`.

`updateSuper()` reads the superblock buffer, writes the new state synchronously, records log device and serial for mounted state, and sets `JFS_DASD_PRIME` on clean unmount when DASD tracking is enabled. `JFS_NOINTEGRITY` remaps mount/clean state transitions through `sbi->p_state`.

## Dependencies

The file depends on Linux superblock, buffer-head, block-device, and `ilog2()` helpers. JFS dependencies include incore superblock state, filesystem constants, superblock layout, inode map (`diReadSpecial`, `diMount`, `diUnmount`, `diFreeSpecial`), block map (`dbMount`, `dbUnmount`), metapage page-cache handling, and log manager calls.

## Integration Points

- Called from the JFS VFS superblock setup path outside this subset.
- `jfs_mount_rw()` initializes the log manager before any read-write metadata changes.
- The special inodes mounted here are later used by transaction, metapage, block-map, inode-map, and unmount paths.
- `logMOUNT()` records a replay barrier so logredo does not process stale records past a fresh mount point.

## Risks

- Error unwinding must match partial mount progress exactly; leaked special inodes or mounted maps would corrupt later unmount attempts.
- Superblock validation only allows `PSIZE` block size; relaxing that requires broad metapage and log review.
- Dirty superblocks are rejected for read-write mounts; incorrect state handling can mount an unrecovered filesystem writable.
- `JFS_BAD_SAIT` detection mutates the in-memory buffer flag before `brelse()` but does not necessarily persist there; callers rely on the imported `sbi->mntflag`.
- Remount truncates map inode pages and remounts maps; failures can leave partially refreshed state.

## Test/Build Signals

- Mount tests should include primary and secondary superblock read fallback, clean read-write mount, dirty read-write rejection, read-only dirty mount behavior, and remount read-write after fsck changes.
- Journal mode tests should cover inline and external log descriptors.
- Failure injection on each `diReadSpecial()`, `diMount()`, and `dbMount()` step should verify unwind correctness.
