# Research: sources/linux/drivers/md/dm-cache-target.c

## Purpose

This file implements the Device Mapper `cache` target. It maps a logical block device over a slow origin device and a faster cache device, persists cache metadata on a separate metadata device, and coordinates cache hits, misses, promotions, demotions, writeback, writethrough, passthrough invalidation, flushes, discards, suspend/resume, status output, and runtime messages.

## Important APIs/Data Structures

- `struct cache` is the central target state. It stores the DM target pointer, origin/cache/metadata devices, metadata handle `struct dm_cache_metadata *cmd`, policy object `struct dm_cache_policy *policy`, dirty/discard/invalid bitsets, migration and deferred-bio workqueues, `dm_bio_prison_v2`, `dm_kcopyd_client`, commit batcher, I/O tracker, feature flags, and statistics.
- `enum cache_metadata_mode` tracks write, read-only, and fail metadata states. `enum cache_io_mode` selects writeback, writethrough, or passthrough data behavior.
- `struct cache_features` captures table-selected features: metadata version, discard passdown, and cache I/O mode. `struct cache_stats` is a set of atomics surfaced through target status.
- `struct per_bio_data` is DM per-I/O state used for tick accounting, duplicate writethrough bios, prison cell references, hooked endio state, and original length accounting.
- `struct dm_cache_migration` models a policy operation in flight, including the policy work item, optional overwrite bio, prison cell, and continuation work.
- The DM target hooks are registered through `cache_target`: `cache_ctr`, `cache_dtr`, `cache_map`, `cache_end_io`, `cache_postsuspend`, `cache_preresume`, `cache_resume`, `cache_status`, `cache_message`, `cache_iterate_devices`, and `cache_io_hints`.

## Control Flow

- Module initialization allocates slab caches and registers the `cache` target. Target construction parses metadata/cache/origin devices, cache block size, features, policy name and policy args, opens metadata, allocates bitsets, creates the policy, workqueue, bio prison, kcopyd client, migration mempool, and commit batcher.
- `cache_map()` initializes per-bio data, bypasses partial tail blocks to the origin, defers flush/discard bios to the worker, and otherwise calls `map_bio()`.
- `map_bio()` detains the origin block in the bio prison, asks the policy for a cache lookup and possible background work, and maps misses to origin or hits to cache/origin depending on writeback, writethrough, and passthrough mode. Optimisable full-block writes can start a promotion using the write bio itself instead of a full copy.
- Migration flow uses `mg_start()` through lock, quiesce, copy/overwrite, lock upgrade, metadata update, commit if required, unlock, and deferred-bio wakeup. `dm_kcopyd_copy()` performs promotion, demotion, and writeback copies; `dm_bio_prison_v2` prevents conflicting I/O while metadata and data move.
- Flushes are issued after committing metadata through the batcher. Discards update the in-memory discard bitset and may pass down to the origin depending on feature and queue support.
- `cache_preresume()` validates clean metadata, handles cache-device resize, loads mappings into the policy, truncates mappings beyond the target, and reloads discard state. `cache_resume()` restarts background work and periodic commits.
- `cache_postsuspend()` stops background work, drains workers, requeues deferred bios, writes dirty/discard bitsets and policy hints, saves stats, and commits a clean-shutdown flag when all metadata writes succeed.
- `cache_status()` emits info/table/IMA status. `cache_message()` supports policy config changes and `invalidate_cblocks`, which is only allowed in passthrough mode.

## Dependencies

- Device Mapper core target interfaces from the DM headers: target registration, table events, status formatting, device iteration, queue limits, per-I/O data, and remap submission.
- Persistent cache metadata helpers such as `dm_cache_metadata_open`, `dm_cache_commit`, mapping insert/remove/load, dirty and discard bitset APIs, stats APIs, resize APIs, and needs-check handling.
- Cache policy APIs such as `dm_cache_policy_create`, lookup, background work, dirty tracking, residency, config emission, hints, and migration permission.
- Kernel block-layer and concurrency primitives: bios, flush/FUA/discard flags, workqueues, delayed work, rwsems, spinlocks, atomics, mempools, slab caches, and queue limits.
- `dm_kcopyd` for block copying, `dm_bio_prison_v2` for per-block I/O exclusion, `dm_io_tracker` for idleness decisions, and the cache background tracker slab initialized at module load.

## Integration Points

- Userspace integrates via the `dmsetup` table line for the `cache` target and via target messages. The table status path reconstructs devices and saved constructor args instead of deriving a new table line from internal state.
- The metadata device is authoritative for cache mappings, dirty bits, discard state, policy hints, statistics, clean shutdown, resize state, and repair-needed signaling.
- The policy module decides cache residency and background migration candidates, while this file enforces the data movement and metadata update protocol.
- Suspend/resume is a key boundary with DM core: background work is disabled during postsuspend, metadata is synchronized, and mapping/discard state is loaded before resume.
- Queue-limit integration adjusts discard and optimal I/O limits so the virtual device presents cache-block-aligned hints and only passes down discards when the origin supports compatible discard geometry.

## Risks

- Metadata failure handling can move the target into read-only or fail mode; callers must not assume messages, commits, or metadata writes remain available after an error.
- Migration ordering is delicate. The lock, quiesce, data copy or overwrite, lock upgrade, metadata update, and commit order prevents stale cache mappings after crashes.
- Dirty, discard, and invalid bitsets are in-memory mirrors with explicit synchronization points. Missing a writeout or clearing a bit too early can corrupt recovery semantics.
- Passthrough invalidation assumes passthrough mode and deliberately tolerates some races with I/O-triggered invalidation; using it in other modes is rejected.
- Flush/FUA behavior depends on the commit batcher. Reordering issue-after-commit handling risks acknowledging data before the corresponding metadata is durable.
- Resize and partial-tail handling are easy to overlook because the cache block size can differ from the target size and can be non-power-of-two.

## Test/Build Signals

- Build signal: successful compilation requires all DM cache metadata, cache policy, bio prison v2, kcopyd, and background tracker symbols to resolve, and module init must register `cache_target`.
- Runtime construction signal: valid table lines must parse devices, block size, features, policy, and policy args; invalid sizes or metadata access failures surface as target constructor errors.
- Status signal: `dmsetup status` should report metadata usage, cache residency, read/write hit counters, dirty count, feature flags, policy config, metadata mode, and `needs_check`.
- Behavioral signal: read/write hit and miss workloads, writeback and writethrough writes, passthrough invalidation messages, flush/FUA requests, discards with and without passdown, suspend/resume, and cache-device resize exercise the main paths.
- Failure signal: injected metadata or copy errors should switch mode, emit table events, set needs-check where appropriate, and avoid silently completing protected bios with stale mappings.
