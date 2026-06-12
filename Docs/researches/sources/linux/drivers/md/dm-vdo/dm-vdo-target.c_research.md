# Research: sources/linux/drivers/md/dm-vdo/dm-vdo-target.c

## Purpose

`dm-vdo-target.c` is the Linux device-mapper target implementation for VDO. It parses target table lines, creates or updates VDO instances, maps bios into VDO processing, reports status/config/stats, processes dmsetup messages, and orchestrates administrative lifecycle phases for load, suspend, resume, logical growth, and physical growth.

## Important APIs and Data Structures

- `enum admin_phases` and `ADMIN_PHASE_NAMES` define multi-step state machines for pre-load, load, suspend, resume, grow-logical, grow-physical, and prepare-grow-physical operations.
- `TABLE_VERSION`, `REQUIRED_ARGC`, and `POOL_NAME_ARG_INDEX` define supported dm table format versions and compatibility parsing rules.
- `struct instance_tracker` tracks ephemeral VDO instance numbers in a growable bit array protected by `instances_lock`.
- Constructor/destructor hooks are `vdo_ctr()` and `vdo_dtr()`.
- Device-mapper target operations include `vdo_map_bio()`, `vdo_io_hints()`, `vdo_iterate_devices()`, `vdo_status()`, `vdo_message()`, `vdo_presuspend()`, `vdo_postsuspend()`, `vdo_preresume()`, and `vdo_resume()`.
- Module lifecycle is `vdo_init()` and `vdo_exit()`, registering `vdo_target_bio` as target name `"vdo"` version `9.2.0`.

## Control Flow

Table parsing starts in `parse_device_config()`. It validates logical size, version, parent device, physical block count, logical block size, cache size, block-map maximum age, old unused fields, and optional arguments. Optional arguments are either legacy thread config strings or V2+ key/value pairs for deduplication, compression, index sparseness/memory, slab size, max discard, and thread counts.

Construction flows through `vdo_ctr()`. If no VDO with the same dm name exists, `construct_new_vdo()` allocates an instance and `vdo_initialize()` creates the VDO, runs pre-load phases, and installs the config. If an instance already exists, `update_existing_vdo()` parses a new config and prepares permitted growth or backing-device changes.

Bio mapping in `vdo_map_bio()` asserts normal admin state, counts incoming bios, dispatches flushes to `vdo_launch_flush()`, rejects reentry from a VDO-owned work queue with `BUG_ON`, and submits other bios through the data VIO pool.

Administrative operations use `perform_admin_operation()`, which serializes via `admin->busy`, sets a starting phase, launches a completion, waits interruptibly, and returns the completion result. `advance_phase()` moves callbacks across the proper VDO thread for each phase.

Pre-load either formats metadata or loads the super block and decodes components. Load opens journals, optionally repairs/rebuilds, makes the volume dirty, prepares allocation, scrubs slabs, enables compression/dedupe, and handles read-only fallback. Suspend drains packer, data VIOs, dedupe, flushes, logical zones, block map, journal, depot, waits for read-only transitions, and saves the super block when appropriate. Resume writes dirty state if needed, resumes dedupe, depot, journal, block map, logical zones, packer, flusher, and data VIOs.

Growth is split into prepare and commit. Logical growth prepares the block map during table load and commits it during resume. Physical growth validates size, builds a new layout, prepares new slabs, copies journal and summary partitions with `dm_kcopyd`, saves component state, and enables new slabs.

## Dependencies

This file integrates kernel device-mapper APIs, block-layer queue limits, module registration, mutexes, atomics, completions, delay helpers, and dm-kcopyd. It depends heavily on VDO subsystems: block map, completions, data VIOs, dedupe, dump, encodings, flush, recovery journal, repair, slab depot, thread devices/registry, VIO, logging, memory allocation, and device registry helpers.

## Integration Points

- Dedupe: creates hash zones while decoding VDO, starts dedupe index during load, drains hash zones during suspend, resumes hash zones during resume, reports index state in status, and forwards index dmsetup messages.
- Encodings: decodes geometry/superblock component states, validates config, initializes new metadata, and saves components during suspend/load/growth.
- Dump: `dump`, `dump-on-shutdown`, and destructor paths call `vdo_dump()` or `vdo_dump_all()`.
- Device mapper: `vdo_target_bio` exposes all target hooks used by dm core.
- Management tools: table version parsing and `STATUSTYPE_TABLE` preserve the original table line for reload/status compatibility.

## Risks

- Admin phase machines are long and order-sensitive. Reordering drains/resumes can expose I/O to half-resumed components or persist inconsistent state.
- `perform_admin_operation()` waits synchronously from a non-VDO thread; calling it from a base thread is explicitly disallowed and could deadlock.
- Table compatibility code carries legacy skipped fields and old argument indexes; version changes require updating arrays and management tools together.
- Growth preparation and commit are split across table load/resume. A mismatch between prepared and resumed sizes is intentionally rejected but can leave abandoned growth state to clean up.
- Read-only fallback paths deliberately continue in limited modes; error handling must not write misleading clean state to disk.
- Instance tracking is global module state and must release numbers in every constructor failure and destructor path.
- `vdo_map_bio()` assumes dm does not submit normal bios while admin state is non-normal; violations trigger assertions but still need careful lifecycle gating.

## Test/Build Signals

- Build signals include successful registration of target `"vdo"`, complete references for every phase callback, and no table-version array drift.
- Parser tests should cover V0 through V4 table forms, optional key/value parity, invalid slab/memory/thread values, logical-size alignment, and backing-device open failures.
- Lifecycle tests should cover fresh format, load existing clean/dirty volumes, repair-required states, read-only fallback, suspend with and without flush, resume after config changes, and destructor with dump-on-shutdown.
- Growth tests should cover logical no-op/grow/mismatch, physical no-op/grow/mismatch, too-small increments, too many slabs, and kcopyd copy errors.
- Message tests should cover stats/config response paths, dump options, compression on/off, dedupe index messages, invalid messages, and busy exclusive message serialization.
