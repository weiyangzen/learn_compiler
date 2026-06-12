# Research: sources/linux/drivers/md/dm-vdo/logical-zone.c

## Purpose
`logical-zone.c` constructs and manages VDO logical zones. Each logical zone owns logical-block operations for one thread, tracks active write VIO flush generations, coordinates drain/resume administrative actions, and selects physical zones for block allocation.

## Important APIs and Data Structures
- Public functions: `vdo_make_logical_zones()`, `vdo_free_logical_zones()`, `vdo_drain_logical_zones()`, `vdo_resume_logical_zones()`, `vdo_increment_logical_zone_flush_generation()`, `vdo_acquire_flush_generation_lock()`, `vdo_release_flush_generation_lock()`, `vdo_get_next_allocation_zone()`, and `vdo_dump_logical_zone()`.
- Each `logical_zone` owns an `int_map` of LBN operations, a `block_map_zone`, active write list, admin state, completion used for flush notifications, generation counters, and current allocation zone.
- `ALLOCATIONS_PER_ZONE` rotates allocation zones after 128 allocations from the current physical zone.

## Control Flow
- `vdo_make_logical_zones()` allocates a flexible `logical_zones`, initializes each zone, creates default logical threads, and builds an `action_manager` for administrative fan-out.
- Drain scheduling calls `drain_logical_zone()`, which starts draining each zone and completes only when no writes and no generation notification are active.
- Resume scheduling calls `vdo_resume_if_quiescent()` per zone through the action manager.
- Write VIOs acquire a flush generation lock by joining `write_vios` and storing the current generation. Release removes them and may notify the flusher when the oldest active generation advances.
- Generation completion notification bounces from logical-zone thread to flusher thread and back until pending generation notifications are caught up.

## Dependencies
- VDO dependencies include action manager, admin state, block map, completion, constants, data VIO, flush, physical zones, and the owning `vdo`.
- Utility dependencies include `int-map`, `memory-alloc`, `permassert`, `logger`, and `string-utils`.

## Integration Points
- The flusher queries `oldest_active_generation`, which is written on the logical-zone thread and read cross-thread with `READ_ONCE`/`WRITE_ONCE`.
- Data write paths call acquire/release generation lock around write processing.
- Allocation paths use `vdo_get_next_allocation_zone()` to distribute physical allocations across physical zones.
- Administrative suspend/resume flows coordinate through the zone action manager.

## Risks
- Thread affinity is central; most operations assert they run on the zone thread. Wrong-thread calls may produce racey generation state.
- Drain completion waits on both the write list and asynchronous flusher notification; missing a notification transition can hang drain.
- `oldest_active_generation` cross-thread reads rely on the limited `READ_ONCE`/`WRITE_ONCE` discipline rather than full locking.

## Test/Build Signals
- Build requires the VDO threading/action-manager and completion infrastructure.
- Tests should cover logical zone creation/free, generation increment assertions, write lock acquire/release ordering, flusher notification when generations become inactive, drain with active writes, resume from quiescent state, and allocation-zone rotation.
