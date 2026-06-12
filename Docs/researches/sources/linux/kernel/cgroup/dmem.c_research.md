# Research: sources/linux/kernel/cgroup/dmem.c

## Purpose
This file implements the dynamic memory cgroup controller. It lets device or driver code register named memory regions, charge allocations against the current cgroup hierarchy, enforce min/low/max limits with page counters, and expose per-region usage and capacity through cgroup files.

## Important APIs and Data Structures
Core structures are `struct dmem_cgroup_region`, `struct dmemcg_state`, and `struct dmem_cgroup_pool_state`. Regions carry a name, size, kref, RCU head, pool list, and unregister flag. Pool states connect a cgroup to a region and embed a hierarchical `struct page_counter`.

Exported APIs include `dmem_cgroup_register_region()`, `dmem_cgroup_unregister_region()`, `dmem_cgroup_try_charge()`, `dmem_cgroup_uncharge()`, `dmem_cgroup_pool_state_put()`, and `dmem_cgroup_state_evict_valuable()`. Cgroup callbacks are `dmemcs_alloc()`, `dmemcs_offline()`, and `dmemcs_free()`, registered in `dmem_cgrp_subsys`.

## Control Flow
Drivers first register a region, which adds it to the global `dmem_cgroup_regions` list under `dmemcg_lock`. A charge gets the current dmem css, finds or creates the cgroup/region pool chain with `get_cg_pool_unlocked()`, then calls `page_counter_try_charge()`. On success, the returned pool owns references that must be released through `dmem_cgroup_uncharge()`. On limit failure, the optional limiting pool is referenced for eviction decisions.

Control-file writes to `min`, `low`, and `max` parse one or more `region limit` lines, look up each region by RCU-protected name, create the pool if necessary, and apply the new page-counter threshold. Reads iterate registered regions and print current, min, low, max, or capacity values. Region unregister removes the region from global lookup, unlinks all pools, marks the region unregistered, and releases final references after RCU grace periods.

## Dependencies
The implementation depends on cgroup core, task css lookup, RCU list traversal, a global spinlock, krefs, refcounts, page_counter hierarchy APIs, memory-size parsing through `memparse()`, kernfs cftypes, and seq_file output.

## Integration Points
Device or subsystem code integrates by registering a dmem region and using the exported charge/uncharge APIs around allocations. The cgroup controller exposes `capacity` at the root and `current`, `min`, `low`, and `max` in cgroups. Eviction logic can call `dmem_cgroup_state_evict_valuable()` to decide whether a candidate pool is reclaimable relative to min/low protection.

## Risks
The main risk is lifetime correctness across region unregister, css teardown, RCU readers, and outstanding charged allocations. Pool parent links and page_counter parents must be initialized consistently even when pools are created recursively. Limit writes create pools, so malformed or stale region names must not leak references. Charge failure paths must release css and pool references exactly once.

## Test and Build Signals
Build coverage requires the dmem cgroup headers and cgroup controller registration. Runtime tests should register/unregister regions, read `dmem.capacity`, write `dmem.min`, `dmem.low`, and `dmem.max`, charge and uncharge from nested cgroups, trigger `-EAGAIN` limit failures, verify limiting-pool references for eviction, and race region unregister against lookups and cgroup teardown under KASAN/lockdep.
