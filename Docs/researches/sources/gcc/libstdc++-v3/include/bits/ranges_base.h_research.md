# Research: sources/gcc/libstdc++-v3/include/bits/ranges_base.h

## Purpose

`ranges_base.h` is the foundational internal header for libstdc++'s `<ranges>` support. It defines the range access customization point objects (CPOs), the core range/view concepts, iterator and sentinel aliases, borrowed-range behavior, const-access CPOs, and the generic iterator movement primitives that higher-level range algorithms depend on. This file is infrastructure rather than a user-facing algorithm implementation layer.

## Important APIs and Data Structures

- `disable_sized_range` and `enable_borrowed_range` are customization flags that let types opt out of `sized_range` or opt into borrowed-range semantics.
- `ranges::__detail::__maybe_borrowed_range` is the key concept behind `borrowed_range`; rvalue ranges are only accepted when explicitly marked borrowable.
- `ranges::__access` contains the access CPO implementations:
  - `_Begin`, `_End`
  - `_RBegin`, `_REnd`
  - `_Size`, `_SSize`, `_Empty`, `_Data`
  - `_CBegin`, `_CEnd`, `_CRBegin`, `_CREnd`, `_CData`
- The public inline CPO objects are published through `_Cpo`, e.g. `ranges::begin`, `ranges::end`, `ranges::size`, `ranges::cbegin`, `ranges::cdata`.
- Core concepts and aliases:
  - `range`, `borrowed_range`, `sized_range`, `view`, `viewable_range`
  - `input_range`, `forward_range`, `bidirectional_range`, `random_access_range`, `contiguous_range`, `common_range`
  - `iterator_t`, `sentinel_t`, `range_value_t`, `range_reference_t`, `range_difference_t`, `borrowed_iterator_t`
- View support:
  - `view_base`
  - `enable_view`
  - `view_interface` forward declaration
- Iterator operation CPOs:
  - `ranges::advance`
  - `ranges::distance`
  - `ranges::next`
  - `ranges::prev`
- Utility marker types:
  - `dangling`
  - `from_range_t` and `from_range` when the relevant C++23 feature macro is enabled
- Container-range helpers under `std::__detail` expose `__container_compatible_range`, `__range_key_type`, `__range_mapped_type`, and `__range_to_alloc_type` for container constructors and deduction guides.

## Control Flow

Range access CPOs follow the standard three-tier dispatch pattern:

1. Prefer native array handling when possible.
2. Otherwise prefer a valid member operation such as `.begin()` or `.end()`.
3. Otherwise fall back to ADL-discovered free functions while using deleted poison pills like `begin() = delete` and `end() = delete` to prevent accidental pickup of unrelated `std::begin`/`std::end`.

Reverse access follows a similar pattern, but `_RBegin` and `_REnd` can synthesize reverse iterators from forward iterators when a type is reversible but lacks direct `rbegin`/`rend` members.

`ranges::advance` is the central iterator-motion engine:

- For random-access iterators it uses arithmetic.
- For bidirectional iterators it handles positive and negative counts with loops.
- For weaker iterators it asserts non-negative movement and increments linearly.
- The bounded overload can stop early at a sentinel and return the unconsumed distance.

`ranges::distance` prefers constant-time subtraction for sized sentinels and `ranges::size` for sized ranges; otherwise it counts by incrementing. `ranges::next` and `ranges::prev` are thin wrappers over `advance`.

`borrowed_iterator_t` converts iterator-returning algorithms into either a real iterator type or `dangling`, which is how later range algorithms avoid returning invalid iterators from non-borrowed rvalues.

## Dependencies

- Standard/internal headers: `<initializer_list>`, `bits/stl_iterator.h`, `ext/numeric_traits.h`, `bits/max_size_type.h`, `bits/version.h`, and optionally `bits/utility.h`.
- Heavy dependence on the C++20 concepts and iterator framework already defined elsewhere in libstdc++.
- The file is feature-gated by `__cplusplus > 201703L` and several libstdc++ feature macros such as `__glibcxx_ranges_as_const`, `__glibcxx_ranges_to_container`, and `__glibcxx_containers_ranges`.

## Integration Points

- `ranges_algobase.h`, `ranges_algo.h`, and `ranges_uninitialized.h` all build directly on `range`, `iterator_t`, `borrowed_iterator_t`, and the movement/access CPOs defined here.
- Container constructors and deduction guides use `from_range_t` and the `__container_compatible_range` helpers.
- View implementations in `ranges_util.h` rely on `view_interface`, `enable_view`, and `viewable_range`.
- Comparator/projection-heavy algorithms indirectly depend on this header because all algorithm overload sets use the concepts and aliases introduced here.

## Risks

- CPO dispatch is subtle. Mis-specifying member functions or ADL hooks on a custom range type can silently change overload selection.
- Borrowed-range behavior is safety-critical. A missing `enable_borrowed_range` specialization can force conservative `dangling` returns; an incorrect specialization can expose invalid iterators.
- `advance` and `prev` rely on assertions to reject invalid negative movement for non-bidirectional iterators. In unchecked builds that becomes a caller contract issue rather than a runtime guard.
- Feature-macro branches alter available APIs (`cbegin` const-iterator machinery, `from_range`, container helpers), so behavior depends on the configured language/library level.

## Test and Build Signals

- Internal-header comment says it is not meant for direct inclusion; it is consumed by higher-level standard headers like `<ranges>`.
- Compilation is gated on C++20-or-later library mode and, for some APIs, C++23/C++26 feature macros.
- Multiple `_GLIBCXX_RESOLVE_LIB_DEFECTS` notes indicate this file incorporates LWG defect fixes, which is a strong signal that behavior is conformity-sensitive.
- `__glibcxx_assert`, `constexpr`, `consteval`, and `noexcept` propagation show that both debug-mode checking and compile-time evaluation are intended validation paths.

