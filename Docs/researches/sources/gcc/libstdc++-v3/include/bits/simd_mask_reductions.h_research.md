# Research: sources/gcc/libstdc++-v3/include/bits/simd_mask_reductions.h

## Purpose
This header exposes the public mask reduction API for C++26 `<simd>`. It turns internal `basic_mask` predicate/count/index hooks into user-facing functions such as `all_of`, `any_of`, `none_of`, `reduce_count`, `reduce_min_index`, and `reduce_max_index`.

## Important APIs/data structures
- `all_of(const basic_mask<...>&)`, `any_of(...)`, and `none_of(...)`.
- `reduce_count(const basic_mask<...>&)`.
- `reduce_min_index(const basic_mask<...>&)` and `reduce_max_index(const basic_mask<...>&)`.
- Scalar convenience overloads for `same_as<bool> auto` mirror the mask API for one-lane logical values.

## Control flow
- Every public overload is a thin inline wrapper over `basic_mask` internals from `simd_mask.h`.
- `reduce_count` has one real branch:
  - size-1 masks return `+__k[0]`,
  - vector-mask ABIs use `-reduce(-__k)` to reinterpret the mask as numeric data and reuse vector reduction machinery,
  - all other masks call `__k._M_reduce_count()`.
- `reduce_min_index` and `reduce_max_index` always defer to `_M_reduce_min_index` and `_M_reduce_max_index`, leaving empty-mask preconditions to the underlying mask implementation.
- Scalar bool overloads bypass mask storage completely and return direct boolean/integer results.

## Dependencies
- Includes `simd_mask.h` and depends entirely on its `basic_mask` representation and internal reduction helpers.
- Uses the generic `reduce` algorithm indirectly for vector-mask count reduction.
- Depends on the same C++26 gate and psABI diagnostic suppression used by the rest of the `<simd>` implementation.

## Integration points
- Serves as the public front door for mask reductions while keeping all representation-specific logic in `simd_mask.h`.
- Interacts with `simd_reductions.h` conceptually through the shared `reduce` pattern; `reduce_count` explicitly reuses vector reduction on vector-mask ABIs.
- Code using `basic_vec` comparisons will typically feed the resulting mask objects into these functions.

## Risks
- Semantics rely on internal `basic_mask` hooks preserving consistent behavior across scalar, bitmask, and vector-mask representations.
- `reduce_min_index` and `reduce_max_index` inherit the empty-mask precondition from `basic_mask`; callers that skip guarding with `any_of` can trigger contract violations.
- The vector-mask count fast path depends on unary minus and vector reduction behavior staying aligned with mask truth-value encoding.

## Test/build signals
- Header is active only under `__cplusplus >= 202400L`.
- It contains no standalone algorithms beyond dispatch, so regression value comes from integration tests that cover each mask representation and scalar-bool overload.
- The presence of `[[gnu::always_inline]]` on every entry point signals that this file is expected to compile away almost entirely in optimized libstdc++ builds.
