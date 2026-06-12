# Research: sources/linux/drivers/gpu/drm/i915/i915_gem_evict.h

## Purpose
This header declares the GTT address-space eviction API used by binding and VM management code.

## Important APIs/Data Structures
- `i915_gem_evict_something()` frees an arbitrary hole matching size/alignment/color/range constraints.
- `i915_gem_evict_for_node()` frees a specific target node range.
- `i915_gem_evict_vm()` evicts all evictable VMAs from a VM and can return a busy object reference through `busy_bo`.

## Control Flow
No implementation control flow is present. All functions require the caller to coordinate with the address-space mutex as documented in the implementation and to handle `-ENOSPC`, `-EINTR`, or `-EBUSY` retry behavior.

## Dependencies
It forward declares `struct drm_mm_node`, `struct i915_address_space`, `struct i915_gem_ww_ctx`, and `struct drm_i915_gem_object`, avoiding heavy includes.

## Integration Points
`i915_gem_gtt.c` uses the first two helpers during placement. Execbuf and VM teardown/defragmentation paths use `i915_gem_evict_vm()`.

## Risks
Callers must understand that eviction frees virtual address space only; it does not reclaim backing pages. Misusing `busy_bo` without dropping the VM mutex before retrying can deadlock.

## Test/Build Signals
Build coverage checks declarations against the implementation. GTT placement selftests and runtime binding stress catch behavior regressions.
