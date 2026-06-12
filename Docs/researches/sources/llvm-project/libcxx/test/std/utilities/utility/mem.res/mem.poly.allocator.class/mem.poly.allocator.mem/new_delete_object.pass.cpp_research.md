# Research: sources/llvm-project/libcxx/test/std/utilities/utility/mem.res/mem.poly.allocator.class/mem.poly.allocator.mem/new_delete_object.pass.cpp

## Purpose
This libc++ conformance test checks object new/delete convenience functions on polymorphic_allocator. It exercises the standard library behavior with compile-time assertions, runtime assertions, or both.TODO: Change to XFAIL once https://llvm.org/PR40995 is fixed test_memory_resource requires RTTI for dynamic_cast <memory_resource> polymorphic_allocator::new_object() polymorphic_allocator::delete_objec.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::pmr::memory_resource`, `std::pmr::polymorphic_allocator`. Local helper types, aliases, or fixtures visible in this file are `T`, `TrackConstruction`, `S`. These entities form the assertions for std::pmr::polymorphic_allocator behavior.

## Control Flow
The file is a runtime/compile pass test. Control flow centers on `test`, `main`. It drives runtime `assert` checks.

## Dependencies
standard/library headers: `<algorithm>`, `<cassert>`, `<concepts>`, `<memory_resource>`; test-support headers or local helpers: `tracking_mem_res.h`; pmr tests depend on allocator/resource contracts in `<memory_resource>` and sometimes on local tracking resources declared in the listed helper header.

## Integration Points
Integrates with the `<memory_resource>` pmr test suite, allocator-aware construction tests, and container alias synopsis checks for pmr containers.

## Risks
Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes; Allocator/resource tests are sensitive to alignment, upstream allocation counts, and exception paths.

## Test/Build Signals
normal `.pass.cpp` lit test: compile and execute unless lit annotations restrict it; uses runtime assertions; lit annotations include UNSUPPORTED: c++03, c++11, c++14, c++17, UNSUPPORTED: availability-pmr-missing, UNSUPPORTED: no-rtti.
