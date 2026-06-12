# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/set/multiset.nodiscard.verify.cpp

## Purpose
Verifies that observer and lookup APIs on `std::multiset` are marked `[[nodiscard]]`.

## Important APIs/Data Structures
Uses `<set>`, `test_macros.h`, ordinary and const `std::multiset` instances, plus transparent comparator/key test types for heterogeneous lookup in C++14 and later.

## Control Flow
Function `test` deliberately discards iterators, size/empty results, allocator/comparator accessors, extract node handles, and lookup results. Standard-version guards enable heterogeneous overloads, `extract`, and `contains` as available.

## Dependencies
Compile-time verify test using `expected-warning` annotations. Standard-mode gates come from `TEST_STD_VER`.

## Integration Points
Connects `std::multiset` public declarations to compiler nodiscard diagnostics across const, non-const, reverse, and heterogeneous overload sets.

## Risks
Diagnostic wording and standard-version availability are the main fragility. Mutating operations that intentionally return useful but ignorable values are checked separately or marked no-warning only where appropriate.

## Test/Build Signals
Clang verify must emit nodiscard warnings for every annotated discarded result and no warning for map `operator[]` calls where present.
