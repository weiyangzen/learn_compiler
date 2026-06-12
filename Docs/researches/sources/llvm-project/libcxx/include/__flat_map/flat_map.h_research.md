# Research: sources/llvm-project/libcxx/include/__flat_map/flat_map.h

## Purpose

`flat_map.h` implements libc++'s C++23 `std::flat_map`: an ordered associative map backed by two sequence containers, one for keys and one for mapped values. It provides map-like lookup and modifier APIs while preserving a sorted, duplicate-free key container and positional correspondence between `keys` and `values`.

## Important APIs and Data Structures

- `template<class _Key, class _Tp, class _Compare, class _KeyContainer, class _MappedContainer> class flat_map`.
- Public aliases include `key_type`, `mapped_type`, `value_type`, `key_compare`, proxy `reference`/`const_reference`, `iterator`, `const_iterator`, `key_container_type`, and `mapped_container_type`.
- `struct containers` stores the two underlying containers as `keys` and `values`.
- `value_compare` compares two proxy map references by key.
- Main APIs include constructors from containers, ranges, iterators, initializer lists, `sorted_unique_t`, allocator-aware overloads, `operator[]`, `at`, `try_emplace`, `insert_or_assign`, `insert_range`, `extract`, `replace`, `erase`, `swap`, `find`, `count`, `contains`, bounds, `equal_range`, comparisons, deduction guides, `uses_allocator`, and `erase_if`.
- Private helpers include `__sort_and_unique`, `__append_sort_merge_unique`, `__try_emplace`, `__try_emplace_hint`, `__insert_or_assign`, `__corresponding_mapped_it`, and `__key_equiv`.

## Control Flow

Construction from unsorted containers zips keys and values, sorts by key, then removes duplicate keys and matching mapped values. Construction through `sorted_unique_t` skips sorting but asserts that keys are sorted and unique. Insertions either do point lookup with `lower_bound` for single-element insertion or append a range, sort the appended tail when needed, merge it into the existing sorted prefix, then unique the zipped range.

Lookup performs binary search over `__containers_.keys`, then derives the mapped iterator by offset into `__containers_.values`. `try_emplace` inserts only on missing keys, while `insert_or_assign` reuses `try_emplace` and assigns through the mapped proxy on collision. Erase and `erase_if` remove corresponding positions from both containers under exception guards.

## Dependencies

The header depends on libc++ algorithms, ranges zip/drop support, proxy iteration from `__flat_map/key_value_iterator.h`, sorted tag definitions, `__flat_map_utils`, allocator construction helpers, transparent comparator detection, exception/scope guards, vector defaults, and C++23 feature gating via `_LIBCPP_STD_VER >= 23`.

## Integration Points

`flat_map` is the public implementation used by the libc++ flat container headers. It integrates with `std::uses_allocator`, class template argument deduction, transparent lookup overloads, range construction, `std::erase_if`, and the internal `__product_iterator` machinery used to treat key/value iterators as a product.

## Risks

The central invariant is that the two containers have equal size and matching sorted positions. Any exception during partial key/value mutation can desynchronize the containers, so most mutating paths clear the container on unrecoverable rollback. Comparator correctness is also critical: inconsistent ordering breaks binary search, sorting, and duplicate removal. `sorted_unique_t` overloads rely on assertions rather than repair.

## Test/Build Signals

Build signals include C++23 compilation, successful deduction-guide resolution, allocator-aware construction, transparent comparator overloads, and no `vector<bool>` instantiation. Behavioral signals include sorted unique keys after all constructors and range inserts, key/value alignment after erases and `erase_if`, correct `operator[]` default insertion, `at` throwing on missing keys, and exception tests confirming either rollback or cleared invariant-preserving state.
