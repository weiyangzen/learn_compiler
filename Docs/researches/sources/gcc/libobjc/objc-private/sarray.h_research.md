# Research: sources/gcc/libobjc/objc-private/sarray.h

## Purpose
`objc-private/sarray.h` defines the sparse-array data structure used for Objective-C dispatch tables. Its design trades dense storage for bucketed or indexed sparse storage and supports copy-on-write sharing.

## Important APIs/Data Structures
Key structures are `struct sbucket`, optional `struct sindex` for three-level mode, and `struct sarray` holding buckets or indices, an `empty_bucket`, a version field for copy-on-write, a reference count, and capacity. Exported operations include `sarray_new`, `sarray_free`, `sarray_lazy_copy`, `sarray_realloc`, `sarray_at_put`, `sarray_at_put_safe`, `sarray_hard_copy`, and `sarray_remove_garbage`; inline accessors include `soffset_decode`, `soffset_encode`, `sarray_get`, and `sarray_get_safe`.

## Control Flow
The header's executable logic is mostly in the inline offset encoders/decoders and element fetchers. Depending on `OBJC_SPARSE2`, `OBJC_SPARSE3`, and `PRECOMPUTE_SELECTORS`, element lookup either decodes a precomputed packed selector offset or computes bucket and element indices directly at access time.

## Dependencies
It depends on `size_t`, pointer-sized arithmetic, and base runtime types that refer to `struct sarray` from class metadata. Build behavior is controlled by compile-time macros selecting the two-level versus three-level representation and selector-offset precomputation.

## Integration Points
`struct objc_class` in `module-abi-8.h` uses `struct sarray *dtable` for method dispatch. Selector management and dispatch-table maintenance elsewhere in the runtime depend on the layout and access patterns declared here.

## Risks
This file encodes low-level performance-sensitive assumptions about bucket sizing and packed selector offsets, so ABI or architecture changes can break lookup correctness or performance. The inline getters also assume the array has been allocated or expanded appropriately; a stale encoded offset or under-sized capacity would produce invalid reads.

## Test/Build Signals
Build success requires consistent macro selection across all translation units using dispatch tables. Runtime verification is fast and correct method lookup via class `dtable` pointers, with safe fallbacks from `sarray_get_safe` when a selector index lies beyond the current capacity.
