# Research: sources/linux/include/drm/drm_pagemap_util.h

## Purpose
`drm_pagemap_util.h` declares utility infrastructure around DRM pagemaps: peer ownership grouping, pagemap cache lookup, shrinker registration, and lockdep-facing helpers.

## Important APIs/Data Structures
The central structures are `struct drm_pagemap_peer`, which embeds into a driver peer object, and `struct drm_pagemap_owner_list`, which owns a mutex-protected list of peers. `DRM_PAGEMAP_OWNER_LIST_DEFINE()` provides a static initializer. APIs include `drm_pagemap_shrinker_add()`, cache lock/unlock and get/set helpers, devm creation of shrinker/cache objects, `drm_pagemap_release_owner()`, and `drm_pagemap_acquire_owner()`.

## Control Flow
A driver maintains an owner list, registers peers, and calls `drm_pagemap_acquire_owner()` with a driver-provided `has_interconnect()` predicate. The utility code can group peers with fast interconnects under a shared owner and later release that ownership. Cache users lock lookup, fetch or install an active `drm_pagemap`, and unlock. Shrinker helpers add pagemaps to reclaim-managed lists.

## Dependencies
The header depends on Linux list and mutex primitives and forward-declared DRM pagemap/cache/shrinker/owner objects. When `CONFIG_PROVE_LOCKING` is enabled, `drm_pagemap_shrinker_might_lock()` is a real declaration; otherwise it compiles away.

## Integration Points
It extends `drm_pagemap.h` by adding higher-level cache and peer-owner management. Drivers using device-private memory can use it to coordinate fast peer migration paths and reclaim behavior.

## Risks
The owner list is shared driver-wide in typical usage, so missing mutex discipline can corrupt peer lists. The `private` pointer and interconnect predicate are driver-defined, so type and lifetime are external risks. Cache users must not hold lookup locks across operations that can deadlock with shrinker paths.

## Test/Build Signals
Build signals include both lockdep and non-lockdep configurations. Runtime tests should cover peer add/acquire/release, owner sharing for connected peers, cache lookup races, and shrinker lock ordering.
