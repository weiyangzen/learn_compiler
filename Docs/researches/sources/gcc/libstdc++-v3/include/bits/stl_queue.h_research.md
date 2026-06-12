# Research: sources/gcc/libstdc++-v3/include/bits/stl_queue.h

## Purpose

This header implements the standard container adaptors `std::queue` and `std::priority_queue`. It does not own a bespoke storage structure; instead it wraps an underlying sequence and restricts access to expose FIFO or heap-based priority semantics.

## Important APIs and data structures

- `template<typename _Tp, typename _Sequence = deque<_Tp>> class queue`
  - stores the underlying container in protected member `c`,
  - exposes `empty`, `size`, `front`, `back`, `push`, `emplace`, `push_range`, `pop`, and `swap`,
  - forwards comparison operators to the underlying container.
- `template<typename _Tp, typename _Sequence = vector<_Tp>, typename _Compare = less<...>> class priority_queue`
  - stores protected members `c` and `comp`,
  - exposes `empty`, `size`, `top`, `push`, `emplace`, `push_range`, `pop`, and `swap`,
  - intentionally does not expose relational operators.
- Deduction guides are provided for container, iterator-pair, and `from_range_t` construction paths.
- `uses_allocator` specializations propagate allocator awareness from the wrapped sequence type.

## Control flow

The file has two distinct adaptor flows.

- `queue` is mostly a thin forwarding wrapper:
  - construction populates `c` directly from a container, iterator range, allocator, or C++23 range,
  - accessors forward to `c.front()`, `c.back()`, `c.size()`, and `c.empty()`,
  - `push`/`emplace` append with `push_back` or `emplace_back`,
  - `pop` removes from the front using `pop_front`.
- `priority_queue` maintains heap invariants over `c`:
  - most constructors finish by calling `std::make_heap(c.begin(), c.end(), comp)`,
  - `push`/`emplace` append to `c` then call `std::push_heap`,
  - `pop` calls `std::pop_heap` then removes the last element with `pop_back`,
  - `push_range` appends or copies the full range and rebuilds with `std::make_heap`.
- Empty-access preconditions are guarded with `__glibcxx_requires_nonempty()` in debug-enabled builds.

## Dependencies

- `<bits/concept_check.h>` for legacy concept checks.
- `<debug/debug.h>` for debug precondition macros.
- `<bits/uses_allocator.h>` in C++11 and later.
- `<ranges>` and `<bits/ranges_algobase.h>` when `__glibcxx_containers_ranges` is enabled.
- Heap maintenance relies on algorithms declared elsewhere, notably `make_heap`, `push_heap`, and `pop_heap`.

## Integration points

- `queue` expects an underlying sequence supporting `front`, `back`, `push_back`, and `pop_front`.
- `priority_queue` requires a random-access underlying sequence because heap algorithms operate on iterator ranges.
- Both adaptors inherit formatting hooks via friend `formatter` declarations when `__glibcxx_format_ranges` is enabled.
- Newer construction paths integrate with ranges through `from_range_t`, `ranges::to`, and `ranges::copy`.
- Allocator-aware construction integrates with allocator-extended container APIs and `uses_allocator`.

## Risks

- Adaptor correctness depends on the wrapped container meeting the undocumented operational expectations beyond matching `value_type`.
- `priority_queue` only preserves ordering if all mutation goes through adaptor APIs; direct mutation of `c` would break heap invariants.
- `push_range` for `priority_queue` rebuilds the heap after bulk append, which is correct but may be expensive for large ranges.
- The large constructor matrix is feature-gated by standard mode and allocator support, which makes compatibility regressions plausible.

## Test/build signals

- `_GLIBCXX_RESOLVE_LIB_DEFECTS` notes document implemented standard fixes such as allocator constructors, iterator constructor requirements, and comparator typedef presence.
- Static assertions in C++17 verify `value_type` matches the underlying container.
- Feature gates show expected test axes:
  - `__glibcxx_adaptor_iterator_pair_constructor`,
  - `__glibcxx_containers_ranges`,
  - `__glibcxx_format_ranges`,
  - `__cpp_lib_three_way_comparison`.
- Debug assertions around emptiness and range validity provide direct signals for negative tests in checked builds.
