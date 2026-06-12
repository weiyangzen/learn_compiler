# Research: sources/llvm-project/libcxx/test/std/utilities/utility/mem.res/mem.res/mem.res.private/protected_members.verify.cpp

## Purpose
This negative libc++ conformance test checks diagnostics for attempts to access protected memory_resource virtual hooks. It is intended to compile under the lit verify harness and confirm that rejected uses produce the expected diagnostics.TODO: Change to XFAIL once https://llvm.org/PR40995 is fixed <memory_resource> monotonic_buffer_resource::do_allocate(size_t, size_t); /* protected */ monotonic_buffer_resource::do_deallocate(void*, siz.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::pmr::memory_resource`, `std::pmr::monotonic_buffer_resource`, `std::pmr::synchronized_pool_resource`, `std::pmr::unsynchronized_pool_resource`. Local helper types, aliases, or fixtures visible in this file are no local named data structures; the file relies on standard-library types and small expressions. These entities form the assertions for memory_resource access control.

## Control Flow
The file is a negative verify test. Control flow centers on `test`. It drives negative compile diagnostics.

## Dependencies
standard/library headers: `<memory_resource>`; pmr tests depend on allocator/resource contracts in `<memory_resource>` and sometimes on local tracking resources declared in the listed helper header.

## Integration Points
Integrates with the `<memory_resource>` pmr test suite, allocator-aware construction tests, and container alias synopsis checks for pmr containers.

## Risks
Diagnostic wording and overload participation can change; expected-error annotations must track intended rejection without overfitting unrelated compiler messages; Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes; Allocator/resource tests are sensitive to alignment, upstream allocation counts, and exception paths.

## Test/Build Signals
lit `verify` test: expected diagnostics are part of the pass condition; contains `expected-error` annotations; lit annotations include UNSUPPORTED: c++03, c++11, c++14, UNSUPPORTED: availability-pmr-missing.
