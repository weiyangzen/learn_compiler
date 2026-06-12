# Research: sources/llvm-project/libcxx/test/std/utilities/utility/mem.res/nodiscard.verify.cpp

## Purpose
This negative libc++ conformance test checks nodiscard diagnostics across pmr memory_resource APIs. It is intended to compile under the lit verify harness and confirm that rejected uses produce the expected diagnostics.TODO: Change to XFAIL once https://llvm.org/PR40995 is fixed check that functions are marked [[nodiscard]] [[nodiscard]] std::pmr::memory_resource::allocate(size_t, size_t); [[nodiscard]] std::pmr::poly.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::pmr::memory_resource`, `std::pmr::memory_resource`, `std::pmr::polymorphic_allocator`. Local helper types, aliases, or fixtures visible in this file are no local named data structures; the file relies on standard-library types and small expressions. These entities form the assertions for libc++ utilities conformance behavior.

## Control Flow
The file is a negative verify test. Control flow centers on `f`. It drives minimal compile/link participation with no complex local control flow.

## Dependencies
standard/library headers: `<memory_resource>`; pmr tests depend on allocator/resource contracts in `<memory_resource>` and sometimes on local tracking resources declared in the listed helper header.

## Integration Points
Integrates with the `<memory_resource>` pmr test suite, allocator-aware construction tests, and container alias synopsis checks for pmr containers.

## Risks
Diagnostic wording and overload participation can change; expected-error annotations must track intended rejection without overfitting unrelated compiler messages; Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes; Allocator/resource tests are sensitive to alignment, upstream allocation counts, and exception paths.

## Test/Build Signals
lit `verify` test: expected diagnostics are part of the pass condition; lit annotations include UNSUPPORTED: c++03, c++11, c++14, c++17, UNSUPPORTED: availability-pmr-missing.
