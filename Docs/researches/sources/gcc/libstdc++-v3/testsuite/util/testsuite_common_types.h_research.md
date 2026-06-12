# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_common_types.h

## Purpose
Acts as the central catalog of reusable test types, typelists, container families, allocator combinations, and compile-time concept generators for libstdc++ tests. It lets tests instantiate the same assertions across broad matrices of standard containers, allocators, integral types, atomics, and operator/property requirements.

## Important APIs/data structures
- Typelist plumbing imported from `__gnu_cxx::typelist`: `null_type`, `node`, `transform`, `append`.
- `allocator_policies<Tp, Thread>`: typelist of five allocator choices (`new_allocator`, `malloc_allocator`, `__mt_alloc`, `bitmap_allocator`, `__pool_alloc`) parameterized by thread-awareness.
- Container typelist generators: `vectors`, `lists`, `deques`, `strings`, `sequence_containers`, `maps`, `unordered_maps`, `sets`, `unordered_sets`, `associative_containers`.
- Type catalogs: `integral_types`, `integral_types_gnu`, `atomic_integrals_no_bool`, `atomic_integrals`, `limits_tl`, `atomics_tl`.
- Compile-time operator/property check functors such as `has_increment_operators`, `has_decrement_operators`, `has_bitwise_operators`, `assignable`, `default_constructible`, `copy_constructible`, `single_value_constructible`, `integral_convertable`, `integral_assignable`, `has_required_base_class`.
- C++11+ constexpr and type-trait validators: `constexpr_comparison_*`, `has_trivial_cons_dtor`, `standard_layout`, `implicitly_default_constructible`, `constexpr_default_constructible`, `compare_exchange_order_lowering`, `test_bitmask_values`.

## Control flow
- Most of the file is declarative: nested `typedef` chains build typelists that later tests iterate over with typelist visitors.
- Container-family structs wrap allocator typelists in shell templates to instantiate concrete STL containers.
- Operator/property check structs use local `_Concept` types and member-pointer formation to force compile-time substitution and requirement checking.
- C++11+ helpers use `static_assert`, constexpr expressions, and atomic operations to validate semantic properties during compilation.
- Later sections conditionally expand the type universe depending on language mode, `char8_t`, and `__int128` support.

## Dependencies
- Standard headers: `<algorithm>`, containers, `<limits>`, `<map>`, `<set>`, `<atomic>`, `<type_traits>`, unordered containers.
- TR1 fallback headers in pre-C++11 mode.
- GNU extensions: `<ext/typelist.h>`, allocator headers under `<ext/...>`.
- Relies on `std::atomic`, `std::numeric_limits`, and compiler intrinsics such as `__is_literal_type`.

## Integration points
- Serves as a shared foundation for many testsuite utilities, especially performance/container stress tests that need to iterate over families of containers or types.
- Works with typelist traversal utilities elsewhere in libstdc++ tests.
- The operator-check functors are meant to be invoked generically from test drivers to ensure candidate library types satisfy standard requirements.

## Risks
- Very dense metaprogramming makes failures noisy and can obscure which concrete instantiation failed.
- Uses GNU-specific allocators and extensions, so some helpers are tightly bound to libstdc++ implementation details.
- Language-version and feature-test branching means tests can cover meaningfully different type sets depending on build mode.

## Test/build signals
- Heavy compile-time scaffold; most problems surface as template instantiation failures rather than runtime errors.
- Multiple conditional sections indicate expected variation across C++98, C++11+, C++14+, and targets with/without `char8_t` or `__int128`.
- Inclusion of both standard and extension allocators suggests tests are checking ABI and behavioral consistency across allocator implementations.
