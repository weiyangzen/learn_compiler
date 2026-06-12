# Research: sources/llvm-project/libcxx/test/support/any_helpers.h

## Purpose
Provides helper types and assertions for `std::any` tests, especially small-object optimization, type containment, constructor argument tracking, and exception safety.

## Important APIs/Data Structures
Defines `IsSmallObject`, `containsType`, `isSmallType`, `assertEmpty`, `assertContains`, `modifyValue`, small/large tracked types, copy-throwing and move-throwing types, `my_any_exception`, `small_tracked_t`, `large_tracked_t`, and `assertArgsMatch`.

## Control Flow
Assertion helpers inspect `std::any` state and contents. Test types update static counters on construction/copy/move/destruction, mutate moved-from values, or throw through `throwMyAnyExpression()` when exceptions are enabled.

## Dependencies
Depends on `<cassert>`, `<typeinfo>`, `<type_traits>`, `<utility>`, `test_macros.h`, and `type_id.h`. It handles RTTI-disabled builds through `RTTI_ASSERT` and `any_cast` fallback checks.

## Integration Points
Used by libc++ `std::any` tests to distinguish small-buffer and heap-storage paths and to check forwarding of constructor argument lists.

## Risks
`IsSmallObject` mirrors implementation assumptions about `std::any` storage size/alignment, so it can be implementation-sensitive. Static counters are global and require test discipline.

## Test/Build Signals
Header-only support. Dependent tests observe counter values, thrown `my_any_exception`, and argument type IDs.
