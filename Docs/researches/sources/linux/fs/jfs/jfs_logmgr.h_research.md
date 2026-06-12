# Research: sources/linux/fs/jfs/jfs_logmgr.h

## Purpose

`jfs_logmgr.h` defines the on-disk JFS journal formats and the in-memory structures used by the log manager. It is the shared contract between transaction logging, metapage writeback, mount/unmount, and log replay tools: record type bits, log page layout, log superblock layout, commit state bits, and exported log manager APIs all originate here.

## Important APIs/Data Structures

- Log geometry constants: `LOGPSIZE`, `L2LOGPSIZE`, `LOGPAGES`, `LOGSUPER_B`, and `LOGSTART_B`.
- `struct logsuper` describes log block 1: magic/version, serial, log size/block size, state, end address, journal UUID/label, and up to `MAX_ACTIVE` active filesystem UUIDs.
- `struct logpage` defines the 4 KiB journal page, including mirrored header/trailer `page` and `eor` fields used to detect torn or partial writes.
- Log record type flags include `LOG_COMMIT`, `LOG_SYNCPT`, `LOG_MOUNT`, `LOG_REDOPAGE`, `LOG_NOREDOPAGE`, `LOG_NOREDOINOEXT`, `LOG_UPDATEMAP`, and `LOG_NOREDOFILE`.
- Redo data subtype flags include inode, xtree, dtree, btroot, EA, ACL, data, new, extend, relocate, and directory xtree markers.
- `struct lrd` is the fixed-size log record descriptor; its union overlays record-specific payloads for redo pages, no-redo filters, update-map records, sync points, mount records, and file/inode filters.
- `struct jfs_log` is the live journal object: active superblock list, backing device, append cursor, sync-point state, group-commit queues, logsync list, write queue, locks, and UUID.
- `struct lbuf` wraps a private log page buffer and its I/O/wqueue state.
- `struct logsyncblk` is a common prefix shared by transaction blocks and metapages so both can live on `log->synclist`.
- Exported APIs declare log open/close/init/shutdown/format, group commit, journal flush/sync point, and the log I/O redrive thread.

## Control Flow

The header models a circular log whose block 0 is unused, block 1 is a log superblock, and blocks from `LOGSTART_B` onward hold packed records. Records are stored as variable-length data followed by a fixed `struct lrd`; the log manager updates page header/trailer eor values as records are written. Replay can reconstruct the valid end of a page by checking the mirrored page/eor fields.

At mount, `lmLogInit()` validates `struct logsuper`, moves the log state from `LOGREDONE` to `LOGMOUNT`, and initializes `struct jfs_log` fields. During normal operation, `lmLog()` writes `struct lrd` descriptors and optional line-vector data. Commit records use `struct tblock` fields and group-commit flags declared here. Sync-point records advance the replay boundary once metapages and transaction blocks have left the logsync list. At final close, `lmLogShutdown()` records the end lsn and returns the superblock to `LOGREDONE`.

## Dependencies

The header includes Linux UUID support and JFS filesystem/lock definitions. It depends on `pxd_t`, `tid_t`, and `lid_t` from the broader JFS type set through included headers, Linux `list_head`, wait queues, spinlocks, mutexes, and `struct file`/block-device concepts used by `struct jfs_log`.

## Integration Points

- `jfs_logmgr.c` implements all exported APIs and consumes every state bit in this header.
- `jfs_txnmgr.h` includes this header so transaction blocks can share `logsyncblk` layout and call `lmLog()`.
- `jfs_metapage.h` duplicates the common logsync prefix at the start of `struct metapage`, allowing metapages to be cast/listed with `struct logsyncblk`.
- `jfs_mount.c` writes `LOG_MOUNT`; `jfs_txnmgr.c` emits redo/map/commit records; recovery code outside this subset must parse `struct logsuper`, `struct logpage`, and `struct lrd`.

## Risks

- Several structures are on-disk ABI. Changing field order, size, endian annotations, or record type values breaks journal compatibility and replay.
- `struct lrd` comments require REDOPAGE, NOREDOPAGE, and UPDATEMAP formats to stay aligned; changing one union arm without the others would break shared replay logic.
- `struct logsyncblk` must remain layout-compatible with the prefixes of `struct tblock` and `struct metapage`; accidental field changes would corrupt list handling.
- Group-commit flags are shared between `struct tblock` and `struct lbuf` paths, so ambiguous flag reuse can cause missed wakeups or premature frees.

## Test/Build Signals

- Build failures in JFS transaction or metapage code often signal broken header contracts.
- Journal replay tests should validate all record types and header/trailer mismatch handling.
- Cross-architecture tests should cover endian conversion and 32-bit/64-bit structure alignment assumptions.
