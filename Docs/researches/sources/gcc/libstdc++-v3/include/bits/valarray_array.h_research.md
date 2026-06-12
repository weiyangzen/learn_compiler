# Research: sources/gcc/libstdc++-v3/include/bits/valarray_array.h

## Purpose
This header is the low-level storage and elementwise algorithm layer for libstdc++ `valarray`. It owns raw allocation/deallocation helpers, construction/destruction routines, plain/strided/indexed/masked copy and fill operations, aggregate helpers like sum/min/max, and the `_Array` wrapper that exposes raw data uniformly to higher `valarray` code.

## Important APIs/Data Structures
Core memory helpers are `__valarray_get_storage`, `__valarray_release_memory`, `__valarray_default_construct`, `__valarray_fill_construct`, `__valarray_copy_construct`, and `__valarray_destroy_elements`.

Elementwise algorithms are heavily overloaded:

- `__valarray_fill` for plain, strided, and indexed destinations,
- `__valarray_copy` for plain-to-plain, strided, indexed, and mixed forms,
- `__valarray_sum`, `__valarray_min`, and `__valarray_max`,
- and `_Array_copier`, which selects `memcpy` for trivial element types and loops otherwise.

`_Array<_Tp>` is the first abstraction layer over raw storage. It simply wraps `_Tp* _M_data`, but that minimal wrapper is enough for the expression-template system to overload on raw-array-backed domains.

The macro-generated `_Array_augmented_*` families implement in-place `+=`, `-=`, `*=`, `/=`, `%=` and bitwise/shift assignment over plain arrays, expression operands, strided/indexed selections, and masked subsets.

## Control Flow
The dominant control-flow pattern is trivial-type branching. For trivial `_Tp`, construction/copy/destruction paths use `__builtin_memset` or `__builtin_memcpy` when valid. For non-trivial types, they fall back to placement new loops and explicit destructor calls.

Data-movement functions are overloaded by addressing mode:

- contiguous arrays use pointer increments,
- strided arrays advance by a stride,
- indexed arrays read index tables,
- masked operations skip elements until the next `true` mask bit,
- expression overloads read values through `__e[__i]`.

The `_DEFINE_ARRAY_FUNCTION` macro expands one conceptual augmented-assignment algorithm into many physical addressing cases, keeping the public `valarray` mutation surface consistent across slices, masks, and lazy expressions.

## Dependencies
The file depends on `bits/c++config.h`, `bits/cpp_type_traits.h`, `bits/new_allocator.h`, `<cstdlib>`, and `<new>`. It also includes `bits/valarray_array.tcc` at the end, so this header is only one part of the full low-level implementation.

## Integration Points
This header is the execution engine underneath the higher-level expression-template headers. `valarray_before.h` and `valarray_after.h` use `_Array` specializations and these helper functions to turn lazy expression nodes into concrete storage operations.

It also integrates with public `valarray` constructors, resize/shift/cshift paths, slice/gslice/index/mask selection, and in-place arithmetic assignment.

## Risks
This file manipulates raw memory directly, so lifetime correctness is the primary risk. The trivial/non-trivial split is performance-critical but must remain semantically exact for non-POD types.

Masked and indexed augmented-assignment paths are also easy to get wrong because they maintain multiple moving pointers/index streams and may skip destination elements. Those loops are compact but brittle.

## Test/Build Signals
Good signals include:

- `valarray<T>` tests with trivial and non-trivial element types,
- copy/fill/resize/shift tests over contiguous, strided, indexed, and masked selections,
- sanitizer runs for lifetime and bounds issues,
- and performance-sensitive builds confirming that trivial-type paths still collapse to bulk memory operations.

Template/build failures are usually straightforward here; the harder bugs are semantic and show up only under `valarray` behavioral tests.
