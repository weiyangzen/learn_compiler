# Research: sources/gcc/libstdc++-v3/include/pstl/numeric_impl.h

## Purpose
This header implements the internal PSTL numeric patterns and bricks. It contains the real reduction, scan, and adjacent-difference logic, including serial, SIMD, and backend-parallel execution paths.

## Important APIs/data structures
- Brick implementations for transform-reduce, transform-scan, and adjacent-difference.
- Pattern overloads for generic tags and `__parallel_tag<_IsVector>`.
- Type trait `is_arithmetic_udop` used to disable some SIMD scan paths for arithmetic types with non-`plus` operators.
- Extensive use of backend entry points such as `__parallel_transform_reduce`, `__parallel_transform_scan`, and `__parallel_strict_scan`.

## Control flow
- Generic-tag patterns call brick functions directly, with vectorization chosen by the tag’s `__is_vector` member.
- Parallel transform-reduce wraps backend calls in `__except_handler`, using a unary extractor and a brick reducer over blocked subranges.
- Parallel scan has two distinct paths: non-floating-point types use `__parallel_transform_scan`, while floating-point types use `__parallel_strict_scan` to preserve stricter scan ordering semantics.

## Dependencies
- Includes `<iterator>`, `<type_traits>`, `<numeric>`, `parallel_backend.h`, `pstl_config.h`, `execution_impl.h`, `unseq_backend_simd.h`, and `algorithm_fwd.h`.
- Depends on backend namespaces selected through `__par_backend`.
- Uses standard algorithms `std::inner_product`, `std::transform_reduce`, `std::adjacent_difference`, and `std::transform`.

## Integration points
- This is the implementation target reached from `glue_numeric_impl.h`.
- It bridges high-level numeric APIs to both SIMD helpers in `unseq_backend_simd.h` and backend-level parallel primitives in `parallel_backend_*`.
- It also feeds non-numeric algorithms indirectly because count/search-style PSTL algorithms rely on transform-reduce-like capabilities elsewhere in the stack.

## Risks
- Parallel numeric correctness depends on associativity, commutativity, and floating-point stability assumptions that differ by code path.
- SIMD scan support is selectively disabled for some operator/type combinations, so performance and behavior depend heavily on trait classification.
- The backend lambdas capture iterators and operators aggressively; subtle iterator invalidation or expensive operator copies could hurt correctness or performance.

## Test/build signals
- This header contains the strongest semantic signals in the numeric subset: floating-point strict scan, vectorized scan fallbacks, and parallel exception wrapping.
- Good tests should separate scalar, SIMD-eligible, and backend-parallel instantiations.
- The presence of `_PSTL_UDS_PRESENT` and scan-specific pragmas in dependent code makes compiler-feature coverage important.
