# Research: sources/llvm-project/libcxx/test/std/utilities/tuple/tuple.tuple/tuple.helper/tuple_size_incomplete.verify.cpp

## Purpose
This negative libc++ conformance test checks diagnostics around incomplete tuple_size misuse. It is intended to compile under the lit verify harness and confirm that rejected uses produce the expected diagnostics.<tuple> template <class... Types> class tuple; template <class... Types> struct tuple_size<tuple<Types...>> : public integral_constant<size_t, sizeof...(Types)> { }; Test that tuple_size<const T> is not.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::tuple`, `std::tuple_size`. Local helper types, aliases, or fixtures visible in this file are `tuple`, `tuple_size`, `Dummy1`, `Dummy2`, `Dummy3`, `Dummy4`, `Dummy5`, `std`. These entities form the assertions for tuple helper metadata and header exposure.

## Control Flow
The file is a negative verify test. Control flow centers on `f`. It drives negative compile diagnostics.

## Dependencies
standard/library headers: `<tuple>`, `<array>`, `<type_traits>`.

## Integration Points
Integrates with libc++ tuple conformance coverage and guards tuple-like protocol behavior used by structured bindings, pair/array interop, ranges, and comparison algorithms.

## Risks
Diagnostic wording and overload participation can change; expected-error annotations must track intended rejection without overfitting unrelated compiler messages; Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes; Tuple tests are template-heavy; small signature or constraint changes can silently alter SFINAE and structured-binding behavior.

## Test/Build Signals
lit `verify` test: expected diagnostics are part of the pass condition; contains `expected-error` annotations; lit annotations include UNSUPPORTED: c++03.
