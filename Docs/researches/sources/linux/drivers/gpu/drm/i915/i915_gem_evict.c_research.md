# Research: sources/linux/drivers/gpu/drm/i915/i915_gem_evict.c

## Purpose
This file implements eviction of i915 VMAs from GTT address spaces to make virtual address ranges available. It is address-space eviction, not backing-memory reclaim.

## Important APIs/Data Structures
- `i915_gem_evict_something()` scans an address space to free a hole matching size, alignment, color, and range constraints.
- `i915_gem_evict_for_node()` evicts VMAs overlapping a fixed target node.
- `i915_gem_evict_vm()` evicts all idle VMAs from an address space.
- Helper concepts include `grab_vma()`/`ungrab_vma()` for object refs and trylocks, `defer_evict()` for active/scanout VMAs, and `ggtt_flush()` to idle GTs and retire GGTT requests.
- Eviction uses DRM MM scan state and `vma->evict_link` temporary lists.

## Control Flow
`i915_gem_evict_something()` assumes `vm->mutex` is held. It initializes a DRM MM scanner based on placement flags (`PIN_HIGH`, `PIN_MAPPABLE`, default best fit), retires requests, and walks `vm->bound_list`. Inactive VMAs are considered first; active or scanout VMAs are deferred by moving them to the tail. Candidate VMAs are trylocked and added to the scan. Once a suitable set is found, it pins selected VMAs temporarily to stabilize the list, unbinds them, then handles color-conflict evictions. If no candidates exist in GGTT and blocking is allowed, it idles all GTs and retries once with `PIN_NONBLOCK`.

`i915_gem_evict_for_node()` expands the search range for cache-color guard pages, rejects unevictable or pinned overlaps, honors nonblocking active rejection, pins/locks overlapping VMAs, then unbinds them.

`i915_gem_evict_vm()` optionally flushes the GGTT, then loops over all unpinned bound VMAs. It separates VMAs whose objects are already locked under the supplied ww context from those it can trylock. If a lock cannot be acquired and `busy_bo` is provided, it returns `-EBUSY` with a referenced object so the caller can drop `vm->mutex` and retry safely.

## Dependencies
The file depends on DRM MM scanning, i915 VMA pin/unpin/unbind state, object RCU refs and reservation locks, GT request retirement/idling, tracepoints, and ww locking context integration.

## Integration Points
GTT insertion and reservation call these functions when no suitable free range exists. Execbuf VM defragmentation uses `i915_gem_evict_vm()` as a last resort. GGTT-specific paths account for global objects such as contexts, rings, and scanouts by idling/retiring GT work.

## Risks
Eviction runs under `vm->mutex`; taking object locks can deadlock unless ww/backoff rules are followed by callers. Pinned or unevictable nodes cause `-ENOSPC`. Active/scanout deferral is heuristic and can lead to stalls when blocking eviction idles the GPU. Temporary pinning is required to avoid list corruption while unbind drops references; changing it is dangerous.

## Test/Build Signals
Selftests are included under `CONFIG_DRM_I915_SELFTEST`. Runtime validation includes VMA binding under fragmentation, fixed-offset softpin collisions, cache-color guard handling, GGTT aperture pressure, nonblocking placement failures, and no lockdep issues with ww eviction paths.
