# Research: sources/llvm-project/libcxx/test/libcxx/containers/container.adaptors/flat.map/nodiscard.verify.cpp

## Purpose
Verifies `[[nodiscard]]` coverage for C++23 `std::flat_map` observers and lookup APIs, including heterogeneous overloads.

## Important APIs/Data Structures
Defines templated `TransparentKey` and `TransparentCompare`, then exercises iterator access, capacity, `at`, rvalue `extract`, comparator access, `keys`, `values`, and lookup functions.

## Control Flow
Function `test` discards results and expects warnings. `operator[]` calls are marked no-warning because their returned references may be intentionally ignored.

## Dependencies
Requires C++23 and includes `<flat_map>` and `<utility>`.

## Integration Points
Connects new flat_map declarations to compiler nodiscard diagnostics across transparent lookup and flat-container-specific accessors.

## Risks
Diagnostic wording and evolving C++23 flat container APIs can affect the test. It only tests one comparator/value type shape.

## Test/Build Signals
Clang verify must emit nodiscard warnings for all annotated discarded results and no warnings for `operator[]`.
