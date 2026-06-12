# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.class/any.observers/has_value.pass.cpp

## Purpose
This test validates `std::any::has_value() noexcept`. It confirms empty, reset, and assigned states for primitive, small, and large contained values.

## Important APIs/Data Structures
The main API is `any::has_value`. The file uses `ASSERT_NOEXCEPT`, `small`, `large`, assignment into `std::any`, and `reset`.

## Control Flow
`main` first verifies `has_value` is `noexcept`. It then checks an empty `any`, reset state, assignment to an integer, and similar state transitions for small and large helper types.

## Dependencies
The file includes `<any>`, `<cassert>`, `test_macros.h`, and `any_helpers.h`.

## Integration Points
`has_value` is the observable state query used by many other `std::any` tests. This file verifies the state flag is updated by construction, reset, and assignment paths.

## Risks
The test is intentionally simple and does not cover moved-from state or failed emplacement. Those transitions are tested in related constructor and modifier files.

## Test/Build Signals
The test is disabled in pre-C++17 modes. Passing requires `has_value` to be `noexcept` and accurately reflect all tested state transitions.
