# Research: sources/gcc/libstdc++-v3/testsuite/18_support/contracts/srcloc.cc

## Purpose
This compile-only C++26 test ensures including `<source_location>` before `<contracts>` does not expose a private constructor or otherwise make overload resolution ambiguous.

## Important APIs/Data Structures
The key API surface is `std::source_location` plus two overloads of `f`, one taking a custom `S` and one taking `std::source_location`.

## Control Flow
Compilation includes the headers in the target order and then checks that `f("")` and `f({""})` do not become ambiguous through an unintended `source_location` construction path.

## Dependencies
Dependencies are `<source_location>`, `<contracts>`, and dg bogus-diagnostic expectations.

## Integration Points
It protects header-order and overload-resolution interaction between new language/library support headers.

## Risks
Narrow scope, but exactly targeted at a subtle overload-participation bug.

## Test/Build Signals
Compile-only signal: // { dg-options "-fcontracts" }; // { dg-do compile { target c++26 } }; f("");   // { dg-bogus "ambiguous" }; f({""}); // { dg-bogus "ambiguous" }.
