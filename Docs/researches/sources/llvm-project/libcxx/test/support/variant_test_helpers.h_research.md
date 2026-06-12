# Research: sources/llvm-project/libcxx/test/support/variant_test_helpers.h

## Purpose
Provides exception, forwarding, and visitor helpers for std::variant tests.

## Important APIs/Data Structures
CopyThrows, MoveThrows, MakeEmptyT, makeEmpty, CallType flags, ForwardingCallObject, ReturnFirst, ReturnArity.

## Control Flow
Throwing helper types drive variant into valueless_by_exception states. ForwardingCallObject records cv/ref call category and argument TypeID for visit forwarding checks. Return helpers validate visitor return values and arity.

## Dependencies
Depends on <type_traits>, <utility>, <cassert>, test_macros.h, and type_id.h; requires C++17 and exception helpers are omitted under no-exceptions.

## Integration Points
Integrated into variant construction, assignment, visitation, and valueless_by_exception tests.

## Risks
Static alive counters require test cleanup. Exception-disabled builds skip key helpers. Forwarding state is global static and not thread-safe.

## Test/Build Signals
Runtime assert checks for valueless_by_exception, alive counts, visitor result values, and recorded call category provide signals.
