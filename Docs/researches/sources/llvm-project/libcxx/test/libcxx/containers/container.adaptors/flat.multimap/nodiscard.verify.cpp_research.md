# Research: sources/llvm-project/libcxx/test/libcxx/containers/container.adaptors/flat.multimap/nodiscard.verify.cpp

## Purpose
Verifies `[[nodiscard]]` coverage for C++23 `std::flat_multimap` observers and lookup APIs, including heterogeneous overloads.

## Important APIs/Data Structures
Defines `TransparentKey` and `TransparentCompare`, then exercises iterator access, capacity, comparator access, `keys`, `values`, and lookup functions on mutable and const flat_multimaps.

## Control Flow
Function `test` discards return values and annotates each with expected nodiscard warnings.

## Dependencies
Requires C++23 and includes `<flat_map>` and `<utility>`.

## Integration Points
Connects flat_multimap declarations to compiler diagnostics for ignored observer and lookup results.

## Risks
Covers one comparator/key family and is sensitive to diagnostic wording. It has no `operator[]`/`at` coverage because multimap lacks those map-only APIs.

## Test/Build Signals
Clang verify must emit nodiscard warnings for each annotated call.
