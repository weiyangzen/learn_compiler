# Research: sources/llvm-project/libcxx/include/__flat_set/flat_multiset.h

## Purpose

`flat_multiset.h` implements libc++'s C++23 `std::flat_multiset`, an ordered multi-key associative container backed by one sorted sequence container. It allows duplicate equivalent keys while presenting set-like lookup and modifier APIs.

## Important APIs and Data Structures

- `template<class _Key, class _Compare, class _KeyContainer> class flat_multiset`.
- Public types include `key_type`, `value_type`, `key_compare`, `value_compare`, random-access wrapper `iterator`, `const_iterator`, and `container_type`.
- Constructors support containers, `sorted_equivalent_t`, iterator ranges, ranges, initializer lists, allocator-aware overloads, and move/copy variants.
- Modifiers include `emplace`, `emplace_hint`, `insert`, `insert_range`, `extract`, `replace`, `erase`, `swap`, and `clear`.
- Lookup includes `find`, `count`, `contains`, `lower_bound`, `upper_bound`, and `equal_range`, with transparent comparator overloads.
- Non-member integrations include deduction guides, `uses_allocator`, and `erase_if`.

## Control Flow

Unsorted construction and insertion sort elements by comparator. Sorted-equivalent paths assert sorted input. Single-element emplacement uses `upper_bound`, placing new equivalent keys after existing equivalents. Hint insertion checks whether the supplied position is valid for the new key; if not, it searches left with `upper_bound` or right with `lower_bound` depending on which side is inconsistent.

Bulk insertion appends into the underlying key container through `__flat_set_utils`, sorts the appended tail unless sorted input was promised, then merges the old sorted prefix with the appended sorted suffix.

## Dependencies

The header depends on `__flat_map/sorted_equivalent.h`, `__flat_set/ra_iterator.h`, `__flat_set/utils.h`, ranges algorithms, binary-search algorithms, allocator construction helpers, transparent comparator detection, exception/scope guards, vector defaults, and C++23 gating.

## Integration Points

`flat_multiset` shares the random-access wrapper and append/emplace utility with `flat_set`. It participates in standard allocator detection and CTAD, and its `erase_if` implementation mutates the private key container through friendship.

## Risks

The sorted invariant is required by every lookup. Invalid sorted-equivalent input can break search behavior when assertions are disabled. Because iterators are wrappers over const iterators, mutation must go through container APIs. Exception paths clear the container when an erase, replace, move assignment, or insert could leave uncertain ordering or storage state.

## Test/Build Signals

Signals include duplicate preservation after construction and insertions, correct `count` and `equal_range`, hint insertion across equivalent ranges, transparent lookup compilation, allocator-aware construction, `erase_if` behavior, assertion diagnostics for unsorted promised input, and C++23-only exposure.
