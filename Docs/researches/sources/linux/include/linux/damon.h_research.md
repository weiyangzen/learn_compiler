# Research: sources/linux/include/linux/damon.h

## Purpose
`damon.h` declares the kernel-facing API for DAMON, the Data Access MONitor, and DAMOS, its data-access-based operation scheme layer. It describes monitoring contexts, targets, adaptive regions, access sampling attributes, scheme filters, quotas, watermarks, action statistics, operation callbacks, and safe callback/walk interfaces for interacting with a running `kdamond` thread.

## Important APIs/data structures
Core data structures are `struct damon_ctx`, `struct damon_target`, and `struct damon_region`. A context owns monitoring attributes, selected `struct damon_operations`, target lists, scheme lists, locks, completion objects, and the `kdamond` task pointer. Targets contain a `pid`, region list, and obsolete marker used during context commit. Regions hold address range, sampling address, access counters, age, and list linkage.

DAMOS structures include `struct damos`, `struct damos_access_pattern`, `struct damos_quota`, `struct damos_quota_goal`, `struct damos_watermarks`, `struct damos_filter`, and `struct damos_stat`. Actions are enumerated by `enum damos_action`; operation backends are identified by `enum damon_ops_id`. The public constructor/management API includes `damon_new_ctx()`, `damon_set_attrs()`, `damon_select_ops()`, `damon_start()`, `damon_stop()`, target/region/scheme add and destroy helpers, `damon_call()`, and `damos_walk()`.

## Control flow
Callers build a `damon_ctx`, select/register operations, add targets and schemes, tune `damon_attrs`, and start one or more contexts. Once running, the `kdamond` thread uses the configured operations to initialize, sample accesses, aggregate counts, update regions, check target validity, apply DAMOS actions, and update stats. External threads should use `damon_call()` or `damos_walk()` for synchronized access while the monitor is active.

## Dependencies
This header depends on list, mutex, completion, memcontrol, time, random, PID, and task infrastructure through included or transitively available kernel headers. It is gated by `CONFIG_DAMON`; most declarations exist only when DAMON is enabled, with the types remaining available for compile-time structure descriptions.

## Integration points
Operation providers implement `struct damon_operations` for virtual, fixed virtual, or physical address spaces. MM policy code can express reclaim, migration, LRU priority, hugepage, and stat-only actions through DAMOS. Users that need runtime-safe inspection integrate through callbacks and walk controls, while sysfs/debug interfaces can map user requests into contexts, targets, regions, schemes, quotas, and filters.

## Risks
Region ranges must remain non-empty and aligned with `min_region_sz`. Quota and interval values can interact with sampling rates and overflow boundaries; `damon_max_nr_accesses()` clamps to `UINT_MAX`. The comments repeatedly mark many fields as private, so external code mutating them directly risks corrupting monitor state. Filter support varies by operations backend, so a scheme that appears valid may not have the intended effect for all `damon_ops_id` values.

## Test/build signals
Build coverage depends on `CONFIG_DAMON` and on operation providers compiling against the callback signatures. Useful validation signals include successful DAMON-enabled kernel builds, exercising start/stop and context commit paths, verifying `damon_call()`/`damos_walk()` completion behavior, and checking that disabled or unsupported actions and filters fail predictably rather than silently corrupting stats.
