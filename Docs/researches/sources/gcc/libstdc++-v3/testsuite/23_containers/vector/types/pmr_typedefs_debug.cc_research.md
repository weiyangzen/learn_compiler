# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/types/pmr_typedefs_debug.cc

## Purpose
Exercises `std::vector` nested typedefs, specialization behavior, or ABI-visible type properties. Most of the validation is expressed as constant-evaluation checks rather than mutable run-time state.

## Important APIs/Data Structures
Key surfaced names include `static_assert`, `__gnu_debug::vector<int`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
There is no meaningful run-time entry point; the test succeeds or fails during parsing, template instantiation, or constant evaluation. `static_assert` drives compile-time validation.

## Dependencies
Headers: `debug/vector`. Language mode constraints: `c++17`. Harness conditions: `dg-options`, `skip-if`. Test support types or helpers: `__gnu_debug::vector<int`.

## Integration Points
Integrates with libstdc++ debug mode, so behavior depends on checked iterators and container-iterator association machinery.

## Risks
Constant-evaluation coverage can miss allocator, ABI, or run-time lifetime issues that only appear outside `constexpr` execution.

## Test/Build Signals
DejaGnu directives: `{ dg-options "-D_GLIBCXX_DEBUG"`; `{ dg-do compile { target c++17 }`; `{ dg-skip-if "" { *-*-* } { "-D_GLIBCXX_PARALLEL" }`. `VERIFY` count: 0. `static_assert` count: 1. Primary headers: `debug/vector`.
