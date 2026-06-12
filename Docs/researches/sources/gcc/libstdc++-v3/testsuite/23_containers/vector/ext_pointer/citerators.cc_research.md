# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/ext_pointer/citerators.cc

## Purpose
Exercises `std::vector` support for allocators with non-standard pointer types. The test uses `main` or helper functions plus `VERIFY` checks to validate observable behavior at run time.

## Important APIs/Data Structures
Key surfaced names include `std::vector`, `VERIFY`, `begin()`, `end()`, `__gnu_cxx::_ExtPtr_allocator<int>`. These are the types, helper wrappers, or operations that the assertions or instantiations are built around.

## Control Flow
`main` calls `test01` before returning. `VERIFY` records semantic postconditions.

## Dependencies
Headers: `<vector>`, `testsuite_hooks.h`, `ext/extptr_allocator.h`. Language mode constraints: `c++11`. Test support types or helpers: `__gnu_cxx::_ExtPtr_allocator<int>`.

## Integration Points
Touches GNU extension support types, which ties the test to libstdc++ extension headers as well as the standard container.

## Risks
Non-standard pointer allocators probe niche allocator traits; regressions here may not be visible in ordinary `std::allocator` testing.

## Test/Build Signals
DejaGnu directives: `{ dg-do run { target c++11 }`. `VERIFY` count: 6. `static_assert` count: 0. Named test routines: `test01`, `main`. Primary headers: `<vector>`, `testsuite_hooks.h`, `ext/extptr_allocator.h`.
