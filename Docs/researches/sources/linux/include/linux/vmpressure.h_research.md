# Research: sources/linux/include/linux/vmpressure.h

## Purpose
This header declares the memory pressure notification state and APIs used by memory cgroups. It records reclaim scanning/reclaiming counters, manages eventfd subscribers, and schedules work to deliver pressure notifications.

## Important APIs/data structures
- `struct vmpressure` stores direct and tree-wide scanned/reclaimed counters, a spinlock protecting those counters, a list of events protected by a mutex, and a `work_struct` for deferred notification.
- APIs under `CONFIG_MEMCG` include `vmpressure()`, `vmpressure_prio()`, init/cleanup helpers, conversions between memcg and vmpressure, and event register/unregister helpers.
- Without `CONFIG_MEMCG`, pressure reporting functions become no-op inline stubs.

## Control flow
Reclaim code reports scan/reclaim activity through `vmpressure()` or priority changes through `vmpressure_prio()`. The vmpressure object aggregates counters under `sr_lock`, schedules work, and notifies registered eventfd listeners according to their thresholds. Registration and unregistration mutate the event list under `events_lock`.

## Dependencies
The header depends on mutexes, lists, workqueues, GFP flags, cgroups, eventfd, and forward-declared `struct mem_cgroup`. Actual pressure calculation and event objects are defined outside this header.

## Integration points
Memory reclaim code, memcg lifecycle code, cgroup eventfd interfaces, and userspace pressure consumers meet at this API. The `memcg_to_vmpressure()` and `vmpressure_to_memcg()` helpers are the bridge between memory cgroups and pressure state.

## Risks
Counters must stay synchronized across direct and tree-wide accounting. Event list traversal requires the mutex; missing it risks use-after-free or missed notifications. In non-memcg builds all pressure calls compile away, so code must not depend on side effects.

## Test/build signals
Build signals include memcg enabled and disabled configurations. Runtime signals include cgroup memory pressure eventfd registration, reclaim workloads that cross pressure thresholds, event cleanup during cgroup teardown, and no-op behavior in non-memcg builds.
