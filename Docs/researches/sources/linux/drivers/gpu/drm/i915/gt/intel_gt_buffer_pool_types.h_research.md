# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool_types.h

## Purpose
This header defines the storage layout for the GT buffer pool and each cached node.

## Important APIs/data structures
`struct intel_gt_buffer_pool` contains a spinlock, four cache lists, and delayed work. `struct intel_gt_buffer_pool_node` combines `i915_active`, the GEM object pointer, list linkage, a union for pool/free/RCU use, an `age` timestamp, map type, and pinned state.

## Control flow
There is no executable flow here. The layout supports transitions between active use (`age == 0`), cached inactive use (`age` set to jiffies), stale free batching through `free`, and RCU freeing through `rcu`.

## Dependencies
It includes Linux list, spinlock, and workqueue types, plus GEM object and i915 active type definitions.

## Integration points
The pool is embedded in `struct intel_gt`, so this type header is included by `intel_gt_types.h`. The implementation file relies on the four fixed buckets and the union members for reuse/free paths.

## Risks
Changing the union or bucket count affects RCU freeing and bucket selection logic. The `u32 pinned` field is used as a boolean and must remain coherent with GEM page pin state.

## Test/build signals
Build failures would expose layout users. Runtime validation is indirect through buffer reuse, stale reaping, and final empty-list assertions.
