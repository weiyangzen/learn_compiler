# Research: sources/llvm-project/libcxx/include/__flat_map/flat_multimap.h

## Purpose

`flat_multimap.h` implements libc++'s C++23 `std::flat_multimap`, an ordered associative container backed by parallel key and mapped-value sequence containers. Unlike `flat_map`, it preserves equivalent keys and keeps all elements sorted by key.

## Important APIs and Data Structures

- `template<class _Key, class _Tp, class _Compare, class _KeyContainer, class _MappedContainer> class flat_multimap`.
- Public types mirror `flat_map`, including proxy key/value references, `__key_value_iterator` iterators, `containers`, and `value_compare`.
- Constructors accept unsorted containers, `sorted_equivalent_t` containers, iterator ranges, ranges, initializer lists, and allocator-aware variants.
- Modifiers include `emplace`, `emplace_hint`, `insert`, `insert_range`, `extract`, `replace`, `erase`, `swap`, and `clear`.
- Lookup includes `find`, `count`, `contains`, `lower_bound`, `upper_bound`, and `equal_range`, including transparent comparator overloads.
- Private helpers include `__sort`, `__append_sort_merge`, `__find_impl`, `__equal_range_impl`, `__lower_bound`, `__upper_bound`, and `__corresponding_mapped_it`.

## Control Flow

Unsorted construction sorts a zipped view of keys and values by key and keeps all elements. `sorted_equivalent_t` construction asserts that keys are already sorted. Single-element insertion computes an insertion position with `upper_bound` so new equivalent-key entries are placed after existing equivalents. Hint insertion validates whether the hint is already within the equivalent-key range; otherwise it uses bounded `upper_bound` or `lower_bound` to find a correct position.

Bulk insertion appends keys and mapped values in parallel through `__flat_map_utils`, sorts only the appended segment unless the caller promised sorted input, and then uses `ranges::inplace_merge` to restore global order. Lookup delegates to binary search on the key container and converts key iterators to product iterators by offset.

## Dependencies

The header depends on `__flat_map/key_value_iterator.h`, `__flat_map/sorted_equivalent.h`, `__flat_map/utils.h`, libc++ algorithms including `equal_range`, ranges sorting/merging, allocator construction helpers, transparent comparator detection, vector defaults, and exception/scope guards.

## Integration Points

`flat_multimap` shares the flat-map proxy iterator and append/emplace helpers with `flat_map`. It exposes C++23 CTAD, allocator traits via `uses_allocator`, non-member `erase_if`, and standard relational comparison. Container adaptor code and user-facing `<flat_map>` includes can layer on this header for the actual implementation.

## Risks

The parallel-container invariant is fragile under exceptions; key and value erases, swaps, replacements, and emplacements use guards that clear the whole container when rollback cannot be guaranteed. Preserving equivalent-key ordering semantics depends on using the correct bound operation. Promised-sorted overloads can admit invalid state if semantic assertions are disabled and callers pass unsorted input.

## Test/Build Signals

Signals include C++23-only availability, successful construction with duplicate keys, correct `count` and `equal_range` spans for duplicates, stable key/value pairing after sort and merge, `emplace_hint` behavior for hints left and right of an equivalent range, transparent lookup compilation, allocator-aware construction, and `erase_if` removing synchronized keys and values.
