# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/pmr_typedefs.cc

## Purpose
Checks polymorphic allocator (`pmr`) typedef coverage for `std::vector`. Most of the validation is expressed as constant-evaluation checks rather than mutable run-time state.

## Important APIs/Data Structures
Key surfaced names include `std::vector`, `static_assert`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
There is no meaningful run-time entry point; the test succeeds or fails during parsing, template instantiation, or constant evaluation. `static_assert` drives compile-time validation.

## Dependencies
Headers: `<vector>`. Language mode constraints: `c++17`.

## Integration Points
The source plugs directly into the libstdc++ testsuite harness and validates one narrow surface area without extra project-local integration code.

## Risks
Constant-evaluation coverage can miss allocator, ABI, or run-time lifetime issues that only appear outside `constexpr` execution.

## Test/Build Signals
DejaGnu directives: `{ dg-do compile { target c++17 }`. `VERIFY` count: 0. `static_assert` count: 1. Primary headers: `<vector>`.
