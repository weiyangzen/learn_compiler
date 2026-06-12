# Research: sources/gcc/libstdc++-v3/include/bits/algorithmfwd.h

## Purpose
This header is the forward-declaration surface for libstdc++ algorithm facilities. It groups and declares the public algorithm names exposed through `<algorithm>`, but intentionally does not provide implementations. Its job is to make signatures, namespace placement, ABI tagging, and standard-version gating available to other headers without pulling in algorithm definitions.

## Important APIs/data structures
- Function template declarations for the standard algorithm families, including search and ordering APIs such as `binary_search`, `equal_range`, `lower_bound`, `upper_bound`, `includes`, and `partition_point`.
- Mutation and copy declarations such as `copy`, `copy_backward`, `copy_if`, `copy_n`, `fill`, `fill_n`, `remove`, `remove_copy`, `replace_copy`, `reverse`, `rotate`, `transform`, `unique`, and `unique_copy`.
- Ordering and heap declarations such as `make_heap`, `push_heap`, `pop_heap`, `sort_heap`, `sort`, `stable_sort`, `next_permutation`, and `prev_permutation`.
- Value-selection declarations such as `min`, `max`, `minmax`, `minmax_element`, and `clamp`.
- The internal `_GLIBCXX_BEGIN_NAMESPACE_ALGO` block contains declarations for names that are organized separately from the earlier `std` declarations, such as `adjacent_find`, `count`, `equal`, `find`, `for_each`, `generate`, `merge`, `mismatch`, `search`, `set_union`, and others.
- Return types rely on `std::pair` and `iterator_traits<...>::difference_type`, so iterator category metadata and pair definitions are part of the contract.

## Control flow
There is effectively no runtime control flow in this file. The important control flow is preprocessor-driven:
- `__cplusplus` gates decide which declarations exist for C++11 and later features such as `all_of`, `any_of`, `find_if_not`, `shuffle`, `none_of`, `partition_copy`, and initializer-list overloads.
- Newer standard feature macros change constexpr levels, e.g. `_GLIBCXX20_CONSTEXPR`, `_GLIBCXX26_CONSTEXPR`, and `_GLIBCXX14_CONSTEXPR`.
- `_GLIBCXX_HOSTED` gates hosted-only declarations such as `stable_partition` and deprecated `random_shuffle`.
- `_GLIBCXX_PARALLEL` conditionally includes `parallel/algorithmfwd.h` after the main declarations.
- `rotate` is placed in inline ABI namespace `_V2`, which is a structural ABI-routing decision rather than runtime logic.

## Dependencies
- `<bits/c++config.h>` supplies namespace/version macros and feature annotations.
- `<bits/stl_pair.h>` provides `std::pair` for algorithms returning iterator pairs.
- `<bits/stl_iterator_base_types.h>` provides iterator traits used in return types.
- `<initializer_list>` is included only for C++11 and later overload sets.
- The file is also sensitive to diagnostic controls via GCC pragmas around C++11 extensions.

## Integration points
- Included by `<algorithm>` as an internal declaration layer.
- Consumed by implementation headers that need the algorithm signatures before definitions are seen.
- Optional integration with parallel algorithms via `parallel/algorithmfwd.h`.
- Namespace/version macros tie these declarations to the libstdc++ ABI and inline-namespace scheme, so any defining header must exactly match these signatures and namespaces.

## Risks
- This is a declarations-only header, so the main risk is drift: any mismatch between a declaration here and the eventual definition elsewhere would create overload, ABI, or ODR problems.
- Standard-version gating is dense; a misplaced `__cplusplus` guard could expose or hide an overload in the wrong language mode.
- Hosted-only declarations such as `stable_partition` and `random_shuffle` create portability differences between hosted and freestanding builds.
- The use of `_GLIBCXX26_ALGO_DEF_VAL_T(...)` in parameter lists means later language-evolution support is threaded into the declarations; incorrect macro expansion would affect overload resolution.

## Test/build signals
- Strong compile-time signals: `__cplusplus`, `_GLIBCXX_HOSTED`, `_GLIBCXX_PARALLEL`, inline ABI namespace markers, and multiple `constexpr` feature macros.
- No runtime tests or implementations are present in this file.
- The header is build-sensitive because it must compile cleanly across many language modes while preserving a stable declaration set.
