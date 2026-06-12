# Research: sources/llvm-project/libcxx/test/std/utilities/utility/mem.res/mem.poly.allocator.class/mem.poly.allocator.mem/select_on_container_copy_construction.pass.cpp

## Purpose
This libc++ conformance test checks polymorphic_allocator container-copy selection semantics. It exercises the standard library behavior with compile-time assertions, runtime assertions, or both.TODO: Change to XFAIL once https://llvm.org/PR40995 is fixed <memory_resource> template <class T> class polymorphic_allocator polymorphic_allocator polymorphic_allocator<T>::select_on_container_copy_con.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::pmr::memory_resource`, `std::pmr::memory_resource`, `std::pmr::polymorphic_allocator`, `std::pmr::get_default_resource`. Local helper types, aliases, or fixtures visible in this file are `T`, `polymorphic_allocator`, `resource`. These entities form the assertions for std::pmr::polymorphic_allocator behavior.

## Control Flow
The file is a runtime/compile pass test. Control flow centers on `main`. It drives runtime `assert` checks, `ASSERT_SAME_TYPE` type identity checks.

## Dependencies
standard/library headers: `<cassert>`, `<cstddef>`, `<memory_resource>`, `<new>`; test-support headers or local helpers: `test_macros.h`; pmr tests depend on allocator/resource contracts in `<memory_resource>` and sometimes on local tracking resources declared in the listed helper header.

## Integration Points
Integrates with the `<memory_resource>` pmr test suite, allocator-aware construction tests, and container alias synopsis checks for pmr containers.

## Risks
Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes; Allocator/resource tests are sensitive to alignment, upstream allocation counts, and exception paths.

## Test/Build Signals
normal `.pass.cpp` lit test: compile and execute unless lit annotations restrict it; uses runtime assertions; lit annotations include UNSUPPORTED: c++03, c++11, c++14, UNSUPPORTED: availability-pmr-missing.
