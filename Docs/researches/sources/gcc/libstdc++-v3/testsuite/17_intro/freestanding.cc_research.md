# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/freestanding.cc

## Purpose
This runtime test validates that the freestanding support subset can be included and used while linking only against `libsupc++`, with feature checks gated by language version.

## Important APIs/Data Structures
It exercises freestanding headers such as `<cstddef>`, `<cstdlib>`, `<exception>`, `<new>`, `<type_traits>`, `<bit>`, and `<version>`. The main observable API is `main()` with several `static_assert`s over library feature macros and types.

## Control Flow
Compilation verifies header availability and compile-time properties; runtime simply returns success from `main()`. Version guards enable newer feature assertions only when the active language mode is new enough.

## Dependencies
It depends on freestanding headers, libsupc++ linkage, and the dg options `-lsupc++ -fvtable-verify=none` for a C++11-and-later run.

## Integration Points
The file integrates with libstdc++’s freestanding contract by ensuring essential headers and traits do not drag in hosted-only runtime dependencies.

## Risks
It is stronger on availability and compile-time conformance than on deep runtime behavior. A target can still pass while hiding subtler ABI or semantics issues in freestanding implementations.

## Test/Build Signals
Run test driven by: // { dg-options "-lsupc++ -fvtable-verify=none" }; // { dg-do run { target c++11 } }. Representative assertions: static_assert( std::has_single_bit(256u) );; static_assert( __cpp_lib_void_t >= 201411L );
