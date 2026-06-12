# Research: sources/llvm-project/libcxx/test/std/utilities/utility/mem.res/mem.poly.allocator.class/mem.poly.allocator.mem/construct_types.pass.cpp

## Purpose
This libc++ conformance test checks polymorphic_allocator construction of allocator-aware and plain object types. It exercises the standard library behavior with compile-time assertions, runtime assertions, or both.TODO: Change to XFAIL once https://llvm.org/PR40995 is fixed test_memory_resource requires RTTI for dynamic_cast <memory_resource> template <class T> class polymorphic_allocator template <class U, class.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::forward`, `std::move`, `std::pmr::memory_resource`, `std::pmr::memory_resource`, `std::pmr::polymorphic_allocator`, `std::pmr::new_delete_resource`. Local helper types, aliases, or fixtures visible in this file are `T`, `polymorphic_allocator`, `U`, `PMATest`, `EAlloc`, `Alloc`, `AllocObj`, `PMR`, `PMA`, `STDA`, `TESTA`. These entities form the assertions for std::pmr::polymorphic_allocator behavior.

## Control Flow
The file is a runtime/compile pass test. Control flow centers on `doTest`, `doTestUsesAllocV0`, `doTestUsesAllocV1`, `doTestUsesAllocV2`, `test_pmr_uses_alloc`, `test_non_pmr_uses_alloc`, `main`. It drives runtime `assert` checks.

## Dependencies
standard/library headers: `<memory_resource>`, `<type_traits>`, `<cassert>`, `<cstdlib>`; test-support headers or local helpers: `test_macros.h`, `test_std_memory_resource.h`, `uses_alloc_types.h`, `controlled_allocators.h`, `test_allocator.h`; pmr tests depend on allocator/resource contracts in `<memory_resource>` and sometimes on local tracking resources declared in the listed helper header.

## Integration Points
Integrates with the `<memory_resource>` pmr test suite, allocator-aware construction tests, and container alias synopsis checks for pmr containers.

## Risks
Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes; Allocator/resource tests are sensitive to alignment, upstream allocation counts, and exception paths.

## Test/Build Signals
normal `.pass.cpp` lit test: compile and execute unless lit annotations restrict it; uses runtime assertions; lit annotations include UNSUPPORTED: c++03, c++11, c++14, UNSUPPORTED: availability-pmr-missing, UNSUPPORTED: no-rtti.
