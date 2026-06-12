# Research: sources/gcc/libstdc++-v3/include/pstl/memory_impl.h

## Purpose
This internal header implements low-level brick operations for uninitialized copy/move and destruction. It provides the core element-lifetime primitives that higher PSTL memory layers can call after dispatch decisions are made.

## Important APIs/data structures
- `__brick_uninitialized_move` in scalar and vector-capable forms.
- `__brick_destroy` in scalar and vector-capable forms.
- `__brick_uninitialized_copy` in scalar and vector-capable forms.
- Vector-capable overloads use `__unseq_backend::__simd_walk_1` and `__simd_walk_2`.

## Control flow
- Scalar overloads use straightforward loops and placement `new` for copy/move construction.
- Vector-capable overloads convert the operation into indexed SIMD walks that apply lambdas over referenced elements.
- Destruction is performed in-place, with the scalar version iterating explicitly and the vector version invoking destructor calls inside a SIMD walk.

## Dependencies
- Includes `<iterator>` and `unseq_backend_simd.h`.
- Uses iterator traits, `std::addressof`, `std::move`, and placement `new`.
- Assumes random-access iterators for the `std::true_type` vector overloads because they subtract iterators and index references.

## Integration points
- Supplies brick-level primitives for higher-level memory algorithms in `glue_memory_impl.h`.
- Integrates with the unsequenced backend to exploit SIMD where iterator/category and backend tags allow it.
- Lives under `__pstl::__internal`, so it is not a direct user API surface.

## Risks
- These functions are marked `noexcept`, so throwing copy/move constructors would violate assumptions if called through the non-trivial paths incorrectly.
- Vector overloads assume indexable iterators and writable references; misuse with unsuitable iterator types would miscompile or fail to instantiate.
- Partial construction rollback is not handled here, so callers must ensure exception-safe orchestration at a higher level.

## Test/build signals
- Small but critical internal building block; failures here would fan out across many memory algorithms.
- Vector and scalar overload pairs give a clear basis for compile tests across iterator categories.
- Inclusion of `unseq_backend_simd.h` is a strong signal that SIMD support must remain compatible with object lifetime operations.
