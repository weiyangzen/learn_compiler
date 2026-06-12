# Research: sources/llvm-project/libcxx/test/std/utilities/tuple/tuple.tuple/tuple.rel/size_incompatible_comparison.verify.cpp

## Purpose
This negative libc++ conformance test checks that size-incompatible tuple comparisons are rejected with diagnostics. It is intended to compile under the lit verify harness and confirm that rejected uses produce the expected diagnostics.Disabled in C++26 and later because tuple comparison between different sizes is constrained since P2944R3. <tuple> template <class... Types> class tuple; template<class... TTypes, class... UTypes> bool .

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::tuple`, `operator==`, `operator<`. Local helper types, aliases, or fixtures visible in this file are `tuple`. These entities form the assertions for tuple relational comparison semantics.

## Control Flow
The file is a negative verify test. Control flow centers on `f`. It drives negative compile diagnostics.

## Dependencies
standard/library headers: `<tuple>`.

## Integration Points
Integrates with libc++ tuple conformance coverage and guards tuple-like protocol behavior used by structured bindings, pair/array interop, ranges, and comparison algorithms.

## Risks
Diagnostic wording and overload participation can change; expected-error annotations must track intended rejection without overfitting unrelated compiler messages; Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes; Tuple tests are template-heavy; small signature or constraint changes can silently alter SFINAE and structured-binding behavior.

## Test/Build Signals
lit `verify` test: expected diagnostics are part of the pass condition; contains `expected-error` annotations; lit annotations include UNSUPPORTED: std-at-least-cxx26, UNSUPPORTED: c++03.
