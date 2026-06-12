# Research: sources/gcc/libstdc++-v3/testsuite/tr1/4_metaprogramming/headers/type_traits/synopsis.cc

## Purpose
Compile-only synopsis conformance check for `<tr1/type_traits>`. It restates the expected public declarations from the TR1 synopsis so missing trait templates or misnamed aliases break compilation.

## Important APIs/Data Structures
The file names every major helper class, category trait, property trait, relationship trait, transformation trait, and `aligned_storage` in `std::tr1`. It is declaration-focused rather than value-focused.

## Control Flow
Compilation is the only execution path. After including the header, the redeclarations inside `namespace std::tr1` must remain compatible with the library-provided declarations.

## Dependencies
This file includes `<tr1/type_traits>`. Shared test harness pieces such as `VERIFY` come from the testsuite headers when they are included.

## Integration Points
This is the top-level namespace surface test for the TR1 type-traits header.

## Risks
It does not verify semantics, partial specializations, or compiler intrinsic wiring. A header can pass this file while still returning wrong answers at runtime or constant-evaluation time.

## Test/Build Signals
Build signal: compile-only via DejaGNU (`// { dg-do compile }`).
