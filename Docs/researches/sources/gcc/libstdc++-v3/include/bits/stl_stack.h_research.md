# Research: sources/gcc/libstdc++-v3/include/bits/stl_stack.h

## Purpose

This header implements `std::stack`, the LIFO container adaptor. Like `queue`, it wraps an existing sequence container and narrows the public API to stack operations instead of defining a custom storage structure.

## Important APIs and data structures

- `template<typename _Tp, typename _Sequence = deque<_Tp>> class stack`
  - protected member `c` stores the underlying container,
  - public typedefs expose `value_type`, references, `size_type`, and `container_type`,
  - constructors support default, container copy/move, iterator-pair, allocator-extended, and C++23 range-based construction,
  - operational APIs are `empty`, `size`, `top`, `push`, `emplace`, `push_range`, `pop`, and `swap`.
- Non-member comparison operators forward comparisons to the wrapped sequence.
- Deduction guides infer stack element/container types from containers, iterator pairs, and ranges.
- `uses_allocator<stack<...>, _Alloc>` forwards allocator awareness from `_Sequence`.

## Control flow

- Construction initializes `c` directly or through `ranges::to` for `from_range_t` overloads.
- `top` delegates to `c.back()`.
- `push` and `emplace` append to the back of `c`.
- `push_range` either uses `append_range` if available on the underlying container or falls back to `ranges::copy` with `back_inserter`.
- `pop` removes from the back of `c`.
- `swap` swaps only the underlying sequence.
- Checked builds guard `top` and `pop` with `__glibcxx_requires_nonempty()`.

## Dependencies

- `<bits/concept_check.h>` for legacy concept checks.
- `<debug/debug.h>` for debug preconditions.
- `<bits/uses_allocator.h>` for allocator support in C++11+.
- `<ranges>` and `<bits/ranges_algobase.h>` when range construction and insertion are enabled.
- The adaptor assumes the underlying sequence supports `back`, `push_back`, and `pop_back`.

## Integration points

- Works with standard sequences such as `deque`, `vector`, or user-defined containers that satisfy the required back-insertion interface.
- Integrates with formatting infrastructure via conditional `formatter` friendship.
- Uses ranges-based construction and insertion in C++23 builds.
- Shares the same adaptor design patterns and defect-resolution strategy as `stl_queue.h`.

## Risks

- Correctness is almost entirely delegated to the underlying sequence type; mismatched semantics or incomplete custom containers will fail here.
- The adaptor intentionally exposes the protected member name `c`, which is standardized and therefore difficult to refactor.
- Range insertion paths depend on subtle detection of `append_range`; fallback copying changes performance characteristics depending on the sequence.
- Like other adaptor headers, constructor overload growth across standards increases the risk of accidental ambiguity.

## Test/build signals

- C++17 static assertions enforce that `_Tp` matches `_Sequence::value_type`.
- `_GLIBCXX_RESOLVE_LIB_DEFECTS` comments track standard-library issue conformance for adaptor requirements.
- Debug preconditions provide direct checked-build coverage targets for empty-stack misuse.
- Feature-test coverage should include classic stack behavior, allocator-aware construction, deduction guides, and C++23 `from_range_t`/`push_range`.
