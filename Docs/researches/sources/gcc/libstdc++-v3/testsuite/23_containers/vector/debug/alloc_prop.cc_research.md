# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/debug/alloc_prop.cc

## Purpose
Exercises libstdc++ debug-mode `vector` checks, iterator safety, or invalidation tracking. Most of the validation is expressed as constant-evaluation checks rather than mutable run-time state.

## Important APIs/Data Structures
Key surfaced names include `std::vector`, `static_assert`, `__gnu_test::propagating_allocator`, `__gnu_test::SimpleAllocator`, `__gnu_debug::vector<T`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
`main` performs the checks directly in the translation unit entry point. `static_assert` drives compile-time validation.

## Dependencies
Headers: `debug/vector`, `<type_traits>`, `testsuite_allocator.h`. Language mode constraints: `c++11`. Test support types or helpers: `__gnu_test::propagating_allocator`, `__gnu_test::SimpleAllocator`, `__gnu_debug::vector<T`.

## Integration Points
Integrates with libstdc++ debug mode, so behavior depends on checked iterators and container-iterator association machinery. Reuses testsuite helper allocators, iterators, ranges, or check helpers instead of open-coding all scaffolding. Exercises exception paths, making the test sensitive to allocator or value-type unwinding and clean-up guarantees.

## Risks
Debug-mode tests can pass while normal-mode behavior regresses, because the checked-container wrappers exercise a different code path. Constant-evaluation coverage can miss allocator, ABI, or run-time lifetime issues that only appear outside `constexpr` execution. Exception-path tests are sensitive to configuration differences such as exceptions being disabled or alternate unwinding details.

## Test/Build Signals
DejaGnu directives: `{ dg-do compile { target c++11 }`. `VERIFY` count: 0. `static_assert` count: 5. Named test routines: `test`, `main`. Primary headers: `debug/vector`, `<type_traits>`, `testsuite_allocator.h`.
