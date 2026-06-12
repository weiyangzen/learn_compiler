# Research: sources/linux/mm/damon/core.c

## Purpose

`core.c` implements the DAMON framework core: operation registration, contexts, targets, regions, DAMOS schemes, runtime parameter commits, worker-thread lifecycle, monitoring loops, adaptive region management, quota and watermark handling, and helper utilities for default physical monitoring ranges.

## Important APIs/Data Structures

- Operations registry APIs: `damon_register_ops()`, `damon_is_registered_ops()`, and `damon_select_ops()`.
- Object lifecycle APIs: `damon_new_ctx()`, `damon_destroy_ctx()`, `damon_new_target()`, `damon_destroy_target()`, `damon_new_region()`, `damon_destroy_region()`, `damon_new_scheme()`, `damon_destroy_scheme()`, and related add/set helpers.
- Runtime control APIs: `damon_set_attrs()`, `damon_set_regions()`, `damon_set_schemes()`, `damon_commit_ctx()`, `damon_start()`, `damon_stop()`, `damon_is_running()`, `damon_kdamond_pid()`, `damon_call()`, and `damos_walk()`.
- DAMOS helpers include filters, quota goals, migrate destinations, watermarks, stats, action scheduling, and scoring through `ctx->ops.get_scheme_score`.
- The central structures are `struct damon_ctx`, `struct damon_target`, `struct damon_region`, `struct damos`, `struct damos_quota`, `struct damos_filter`, and `struct damon_operations`.

## Control Flow

Users create a context, select registered operations, add targets/regions and schemes, set monitoring attributes, then call `damon_start()`. Start creates one `kdamond` thread per context while honoring exclusive-mode constraints. The worker initializes scheduling counters, applies minimum region counts, then loops until explicitly stopped or all operation-specific targets become invalid.

Each loop iteration optionally waits for DAMOS watermarks to activate, asks operation callbacks to prepare access checks, sleeps for the sample interval, checks accesses, and increments the sample counter. At aggregation boundaries, regions with similar access patterns are merged, minimum region counts are reapplied, access counters are reset, and regions may be split again for accuracy. At operation-update boundaries, `ctx->ops.update()` refreshes backend state.

DAMOS scheme application is scheduled per scheme. The core adjusts quotas, filters regions, splits partially matching regions when needed, calls the operation backend `apply_scheme()` callback, updates stats, traces activity, and handles `damos_walk()` callbacks. Online updates use `damon_call()` so commits run inside the worker thread at a safe point. Worker exit destroys targets, cancels pending calls and walks, clears running state, and updates global running-context counters.

## Dependencies

The file depends on `linux/damon.h`, kthreads, completions, mutexes, slab caches, memcg and PSI helpers, system RAM resource walking, tracepoints from `trace/events/damon.h`, and operation-specific callbacks supplied by vaddr/paddr backends. KUnit tests are included from `tests/core-kunit.h`.

## Integration Points

DAMON operation backends register with the core and supply address-space-specific callbacks. DAMON modules and sysfs code build contexts, schemes, filters, quotas, and call `damon_start()` or `damon_commit_ctx()` for runtime updates. Physical-address modules use `damon_set_region_biggest_system_ram_default()`. Tracepoints expose aggregated regions, scheme application, quotas, and interval tuning.

## Risks

Most context mutation must happen before start or through `damon_call()`; direct mutation while `kdamond` runs can corrupt lists or scheduling fields. `damon_commit_dests()` documents a partial-allocation failure state that is safe to destroy but not reuse. Filters can split regions during iteration, so callers must use the expected iteration style. Quota and watermark calculations rely on current memory, PSI, and memcg state and can change scheme aggressiveness significantly. `damon_start()` can partially start a group before a later context fails.

## Test/Build Signals

Build signals include `CONFIG_DAMON`, successful creation of `damon_region_cache` at `subsys_initcall`, and optional `CONFIG_DAMON_DEBUG_SANITY` warnings. Runtime signals include valid kdamond PIDs, tracepoints for aggregation and scheme application, correct completion or cancellation of `damon_call()` and `damos_walk()`, stable region counts within min/max bounds, successful KUnit execution when enabled, and clean `nr_running_ctxs` accounting after stop.
