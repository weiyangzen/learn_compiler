# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.nonmembers/any.cast/any_cast_reference.pass.cpp

## Purpose
This test validates reference and value overloads of `std::any_cast`. It checks that these overloads are not `noexcept`, that return types match the requested value category, that bad casts throw `std::bad_any_cast`, and that lvalue/rvalue casts copy or move correctly.

## Important APIs/Data Structures
The APIs are `any_cast<T>(any&)`, `any_cast<T>(any const&)`, and `any_cast<T>(any&&)`. The test uses helper types `small` and `large`, object counters for copy/move classification, `DisableAllocationGuard`, `std::bad_any_cast`, and type traits.

## Control Flow
`main` checks nothrow status and return types, then tests empty bad casts. `test_cast_to_reference` verifies reference casts for non-const, const, and rvalue `any` without creating objects. `test_cast_to_value` verifies by-value casts from mutable lvalues, const lvalues, mutable rvalues, and const rvalues, inspecting copy and move counters after each case.

## Dependencies
The file includes `<any>`, `<type_traits>`, `<cassert>`, `any_helpers.h`, `count_new.h`, and `test_macros.h`.

## Integration Points
These overloads build on pointer `any_cast` but add throwing behavior and value-category-sensitive extraction. The file is a key integration test for `bad_any_cast`, storage access, and move-from-contained-value semantics.

## Risks
Some assertions depend on helper types that distinguish const-copy from non-const-copy. Rvalue by-value casts intentionally move from the contained object, so incorrect moved-from expectations could mask implementation differences if helpers change.

## Test/Build Signals
The test is disabled before C++17. Passing requires expected exceptions for mismatches, precise return type static assertions, correct copy/move counters, and no allocations during empty bad casts.
