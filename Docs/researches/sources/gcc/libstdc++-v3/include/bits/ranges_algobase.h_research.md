# Research: sources/gcc/libstdc++-v3/include/bits/ranges_algobase.h

## Purpose

`ranges_algobase.h` implements the low-level range algorithms that other headers build on: equality checking, copy/move primitives, backward copy/move, and fill operations. It is the bridge between the abstract range/concept layer in `ranges_base.h` and the much larger algorithm surface in `ranges_algo.h`.

## Important APIs and Data Structures

- Iterator-adapter detection traits in `ranges::__detail`:
  - `__is_normal_iterator`
  - `__is_reverse_iterator`
  - `__is_move_iterator`
- Result carrier types:
  - `out_value_result` when the iota-related feature macro is enabled
  - `in_out_result`
  - aliases `copy_result`, `move_result`, `copy_backward_result`, `move_backward_result`, `copy_n_result`
- Primary algorithm CPOs:
  - `ranges::equal`
  - `ranges::copy`
  - `ranges::move`
  - `ranges::copy_backward`
  - `ranges::move_backward`
  - `ranges::copy_n`
  - `ranges::fill_n`
  - `ranges::fill`
- Internal helpers:
  - `__detail::__assign_one`
  - `ranges::__copy_or_move`
  - `ranges::__copy_or_move_backward`

## Control Flow

`ranges::equal` has several execution paths:

1. It unwraps `__normal_iterator` inputs where possible.
2. For two sized sequences it first compares lengths and exits early on mismatch.
3. For sized, memcmp-compatible integral or pointer sequences using default predicate/projections, it performs a bytewise `__memcmp` fast path.
4. Otherwise it compares projected elements one by one using `std::__invoke`.
5. Range overloads short-circuit on `sized_range` length mismatch before delegating to the iterator overload.

`__copy_or_move` is the core forward transfer engine:

1. Normalize move iterators, reverse iterators, and normal iterators into simpler internal forms.
2. For sized sentinels, attempt a `__builtin_memmove` fast path when source/destination satisfy libstdc++'s `__memcpyable` trait and the evaluation is not constant-evaluated.
3. Otherwise perform element-wise assignment via `__assign_one`, which selects copy or `iter_move` based on `_IsMove`.

`__copy_or_move_backward` mirrors that logic for overlapping backward transfers and likewise prefers `memmove` when the traits permit it.

`fill_n` and `fill` also contain fast-path logic:

- For scalar values written through byte pointers, `fill_n` can use `__builtin_memset`.
- Otherwise both algorithms preserve semantics with ordinary repeated assignment, taking a scalar copy first to avoid repeated loads from a potentially aliasing source object.

## Dependencies

- Includes `<compare>`, iterator internals, `bits/ranges_base.h`, `bits/invoke.h`, `bits/cpp_type_traits.h`, and `bits/stl_algobase.h`.
- Relies on internal libstdc++ traits such as `__memcmpable`, `__memcpyable`, `__is_byte`, and `std::__memcmp`.
- Requires concepts support (`__cpp_lib_concepts`) and C++20-or-later mode.

## Integration Points

- `ranges_algo.h` includes this header and reuses its result types and transfer/fill algorithms throughout higher-level algorithms.
- `ranges_uninitialized.h` delegates trivial raw-memory population to `ranges::copy_n`, `ranges::fill`, and `ranges::fill_n`.
- The performance characteristics of many standard algorithms ultimately depend on the fast paths centralized here, especially for contiguous trivial data.
- `ranges::equal` is reused by algorithms such as `starts_with`, `ends_with`, binary-search helpers, and permutation-related logic in `ranges_algo.h`.

## Risks

- The optimized `memcmp`/`memmove`/`memset` paths depend on subtle type-trait predicates. A bug in those predicates would cause silent semantic breakage, especially around object lifetime, cv-qualification, or nontrivial assignment.
- Several comments explicitly state that specialization coverage is still not at parity with the legacy non-ranges algorithms, so performance and corner-case behavior may differ from older implementations.
- The iterator normalization logic for reverse, move, and normal iterators is compact but delicate; mistakes there would corrupt returned iterator/result types rather than just values.

## Test and Build Signals

- This is an internal header for `<algorithm>`, not a standalone component.
- It is highly constexpr-aware and uses `std::__is_constant_evaluated()` to disable raw-memory builtins during constant evaluation, which suggests dedicated compile-time test coverage is required.
- The file contains defect-resolution notes, TODO parity notes, and heavily constrained templates, all of which point to regression testing focused on iterator categories, projections, and trivial-type optimization eligibility.

