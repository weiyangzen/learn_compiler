# Research: sources/linux/drivers/block/null_blk/zoned.c

## Purpose
Implements zoned block-device behavior for the `null_blk` test driver. The file turns a synthetic null block device into a zoned target with configurable zone geometry, zone-resource limits, zone reports, write-pointer enforcement, and zone-management commands so other kernel paths can test zoned semantics without real hardware.

## Important APIs/Data Structures
- `null_init_zoned_dev()`: validates zone size/capacity settings, allocates `dev->zones`, initializes per-zone metadata, and publishes zoned queue limits.
- `null_register_zoned_dev()`: logs append mode and triggers `blk_revalidate_disk_zones()`.
- `null_report_zones()`: exports in-memory `struct nullb_zone` state through the block-layer reporting callback.
- `null_process_zoned_cmd()`: dispatches write, append, and zone-management requests.
- `struct nullb_zone`: key state carrier for `start`, `len`, `capacity`, `wp`, `type`, and `cond`.
- Resource accounting in `struct nullb_device`: `zone_max_open`, `zone_max_active`, `nr_zones_imp_open`, `nr_zones_exp_open`, `nr_zones_closed`, and `zone_res_lock`.
- Zone-state helpers: `null_open_zone()`, `null_close_zone()`, `null_finish_zone()`, `null_reset_zone()`, `null_set_zone_cond()`.

## Control Flow
Initialization starts in `null_init_zoned_dev()`: it rejects impossible geometries, normalizes capacity and resource limits, allocates the zone array, and initializes conventional zones first and sequential-write-required zones second. Queue limits are then marked with `BLK_FEAT_ZONED` plus append/open/active limits.

I/O flows through `null_process_zoned_cmd()`. Regular writes and zone appends go to `null_zone_write()`, which locks the target zone, enforces write-pointer position and capacity, checks open/active-zone budgets, optionally processes badblocks or memory-backed data movement, advances `zone->wp`, and transitions conditions such as `EMPTY -> IMP_OPEN -> FULL`. Non-write requests generally fall back to `null_process_cmd()` after rejecting offline zones.

Zone-management operations (`OPEN`, `CLOSE`, `FINISH`, `RESET`, `RESET_ALL`) go through `null_zone_mgmt()`, which selects the target zone, rejects read-only/offline states, and applies the relevant transition helper. `RESET_ALL` iterates every sequential zone and clears any mutable zone that is not already empty, read-only, or offline.

Administrative fault injection goes through `zone_cond_store()`: configfs input is parsed as a sector number, mapped to a zone, and toggled into or out of `READONLY`/`OFFLINE` using `null_set_zone_cond()`. That path deliberately invalidates the write pointer with `NULL_ZONE_INVALID_WP` for non-writable zones.

## Dependencies
- Internal `null_blk` types and helpers from `null_blk.h`, including `struct nullb_device`, `struct nullb`, `struct nullb_cmd`, `null_process_cmd()`, `null_handle_memory_backed()`, `null_handle_discard()`, and badblock helpers.
- Block-layer zoned interfaces such as `blk_revalidate_disk_zones()`, `disk_report_zone()`, queue-limit zoned fields, and `REQ_OP_ZONE_*` opcodes.
- Tracepoints from `trace.h` via `trace_nullb_report_zones()` and `trace_nullb_zone_op()`.
- Kernel synchronization primitives: spinlocks for non-memory-backed mode and mutexes for memory-backed mode.

## Integration Points
- Publishes zoned capabilities to the request queue so the block layer and filesystem tests see realistic limits.
- Shares the same command execution path as the rest of `null_blk`, which makes zoned behavior exercise existing badblock and memory-backed code.
- Exposes mutable zone-condition hooks used by configfs-driven test scenarios.
- Returns block-status codes such as `BLK_STS_ZONE_ACTIVE_RESOURCE` and `BLK_STS_ZONE_OPEN_RESOURCE`, allowing upper layers to validate standards-compliant error handling.

## Risks
- Zone-resource accounting is split across per-zone state and global counters; missed transitions would desynchronize `nr_zones_*` counts from actual zone conditions.
- `zone_append` rewrites the request sector in place. Any caller assuming the original sector survives append submission would mis-handle completion semantics.
- `READONLY` and `OFFLINE` use an invalid write-pointer sentinel; code that forgets to check it can turn administrative state into generic I/O errors.
- `RESET_ALL` skips read-only/offline zones by design, so tests that expect a globally clean slate can be surprised if those conditions were injected earlier.

## Test/Build Signals
- Builds as part of `null_blk`; compiler coverage should exercise zoned helper signatures and tracepoint references.
- Runtime signals come from zoned block tests: zone reports, append behavior, open/active-limit exhaustion, and configfs-triggered read-only/offline transitions.
- Boot or module logs from `null_register_zoned_dev()` confirm whether zone append is native or emulated and whether resource limits were auto-adjusted.
