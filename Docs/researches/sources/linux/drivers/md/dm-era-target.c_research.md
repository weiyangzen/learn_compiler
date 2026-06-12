# Research: sources/linux/drivers/md/dm-era-target.c

## Purpose

`dm-era-target.c` implements the Device Mapper `era` target. It tracks which data blocks were written during numbered eras, persists that metadata, supports explicit checkpoints and metadata snapshots, and remaps all data I/O to an origin device while deferring first writes to each block until the current era writeset is durably marked.

## Important APIs/Data Structures

- `struct writeset_metadata` and `struct writeset` represent the current era bitset both on disk and in memory.
- `struct superblock_disk` defines the persistent metadata superblock, including magic, checksum, block sizes, current era, current writeset, writeset tree root, era array root, and metadata snapshot root.
- `struct era_metadata` owns the persistent-data objects: block manager, transaction manager, space map, disk bitset, btree for archived writesets, era array, current writesets, current era, and metadata snapshot state.
- `struct digest` is a coroutine-like state object used by the worker to transcribe archived writesets into the era array in bounded steps.
- `struct era` is the dm target context. It stores metadata and origin devices, block sizing, workqueue, deferred bios, RPC list, digest state, and suspend state.
- `struct rpc` lets status/message/preresume/postsuspend paths run metadata operations in the worker context and wait for completion.

## Control Flow

- `era_ctr()` parses `<metadata dev> <data dev> <data block size>`, opens both devices, validates and stores block size, creates persistent metadata with `metadata_open(..., may_format=true)`, and creates the ordered workqueue.
- Metadata creation opens or formats a superblock. Formatting creates a transaction manager, space map, empty writeset tree, empty era array, and writes the superblock. Opening validates checksum, magic, version, and the configured data block size.
- `era_preresume()` resizes metadata if the target length changed, commits, starts the worker, and rolls over to a new era.
- `era_map()` remaps every bio to the origin device. For non-flush writes whose block is not yet marked in the current writeset, it queues the bio and returns `DM_MAPIO_SUBMITTED`; otherwise it lets the remapped bio pass through.
- `process_deferred_bios()` marks each deferred write block in the on-disk current writeset, commits if new bits were set, updates the in-memory bitset after a successful commit, and then submits the bios.
- `era_postsuspend()` archives the current era through the worker, stops the worker, and commits metadata.
- Archived writesets are digested incrementally by `process_old_eras()`: lookup the lowest era writeset, transcribe marked bits into the era array in `INSERTS_PER_STEP` chunks, then remove the writeset from the tree.
- Messages `checkpoint`, `take_metadata_snap`, and `drop_metadata_snap` run metadata operations through worker RPCs.

## Dependencies

- Device Mapper target APIs, lower-device ownership, dm status/message hooks, queue limit hints, and max I/O length.
- Device Mapper persistent-data libraries: transaction manager, block manager, bitset, btree, array, and space map.
- Linux workqueues, bio lists, spinlocks, completions, RCU, block plugs, module infrastructure, and sector division helpers.

## Integration Points

- Userspace interacts through dm table load, `dmsetup message` checkpoint/snapshot commands, and status output.
- The target uses a metadata device and a separate origin/data device; only the origin device is reported by `iterate_devices()` for normal data I/O.
- Status reports metadata block size, used/total metadata blocks, current era, and held metadata root if a metadata snapshot exists.
- `era_io_hints()` adjusts `io_opt` to align with era block size when inherited limits are incompatible.

## Risks

- Metadata consistency is central. Writes are submitted only after the bitset update and metadata commit succeed; failures currently have FIXME comments for full fail-mode handling.
- `current_writeset` is swapped with RCU so concurrent map paths can safely test bits. Incorrect writeset lifetime or missing synchronization would race I/O classification.
- Digesting archived writesets is incremental to avoid latency spikes, so stale writesets may persist until worker progress catches up.
- Metadata snapshots pin roots and require balanced reference management. Failures during `metadata_take_snap()` and `metadata_drop_snap()` can leak or prematurely drop metadata blocks if changed incorrectly.
- Non-power-of-two data block sizes are supported through sector division, so both fast and slow block-number paths need coverage.

## Test/Build Signals

- Build signals include target registration and successful linkage with persistent-data helpers.
- Table tests should cover invalid argument counts, invalid block sizes, metadata format/open, data block size mismatch on reopen, target resize, and workqueue allocation failure.
- Runtime signals include first-write deferral, repeated writes to already-marked blocks passing through, checkpoint era rollover, metadata snapshot take/drop status changes, suspend/resume commits, and metadata usage reporting.
