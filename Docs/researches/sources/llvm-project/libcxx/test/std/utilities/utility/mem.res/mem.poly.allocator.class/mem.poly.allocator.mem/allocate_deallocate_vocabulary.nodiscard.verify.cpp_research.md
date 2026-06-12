# Research: sources/llvm-project/libcxx/test/std/utilities/utility/mem.res/mem.poly.allocator.class/mem.poly.allocator.mem/allocate_deallocate_vocabulary.nodiscard.verify.cpp

## Purpose
This negative libc++ conformance test checks nodiscard diagnostics for polymorphic_allocator allocation vocabulary APIs. It is intended to compile under the lit verify harness and confirm that rejected uses produce the expected diagnostics.check that functions are marked [[nodiscard]] test_memory_resource requires RTTI for dynamic_cast <memory_resource> polymorphic_allocator::allocate_bytes() polymorphic_allocator::allocate_object() polym.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::pmr::memory_resource`, `std::pmr::polymorphic_allocator`. Local helper types, aliases, or fixtures visible in this file are no local named data structures; the file relies on standard-library types and small expressions. These entities form the assertions for std::pmr::polymorphic_allocator behavior.

## Control Flow
The file is a negative verify test. Control flow centers on `func`. It drives minimal compile/link participation with no complex local control flow.

## Dependencies
standard/library headers: `<memory_resource>`; pmr tests depend on allocator/resource contracts in `<memory_resource>` and sometimes on local tracking resources declared in the listed helper header.

## Integration Points
Integrates with the `<memory_resource>` pmr test suite, allocator-aware construction tests, and container alias synopsis checks for pmr containers.

## Risks
Diagnostic wording and overload participation can change; expected-error annotations must track intended rejection without overfitting unrelated compiler messages; Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes; Allocator/resource tests are sensitive to alignment, upstream allocation counts, and exception paths.

## Test/Build Signals
lit `verify` test: expected diagnostics are part of the pass condition; lit annotations include UNSUPPORTED: c++03, c++11, c++14, c++17, UNSUPPORTED: no-rtti.
