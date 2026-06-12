# Research: sources/gcc/libstdc++-v3/testsuite/18_support/destroying_delete.cc

## Purpose
This runtime C++20 test checks support for class-specific destroying delete and confirms the compiler/runtime route deletion through the `std::destroying_delete_t` overload.

## Important APIs/Data Structures
Important APIs are the custom `operator delete(X*, std::destroying_delete_t)`, the `X::called` flag, `delete x`, and trait support from `<type_traits>`.

## Control Flow
The test allocates an `X`, deletes it, and verifies that the destroying-delete overload set the expected flag.

## Dependencies
Dependencies are `<new>`, `<type_traits>`, and the testsuite `VERIFY` harness under C++20 mode.

## Integration Points
It covers an interaction between core-language deletion semantics and the library-defined tag type `std::destroying_delete_t`.

## Risks
Focused smoke test; it validates dispatch, not every corner of destroying-delete semantics.

## Test/Build Signals
Run signal: // { dg-do run { target c++20 } }; // { dg-add-options no_pch }.
