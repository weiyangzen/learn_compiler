# Research: sources/llvm-project/compiler-rt/lib/orc/tests/unit/unique_function_test.cpp

## Purpose
This unit test validates the ORC runtime `unique_function` move-only callable wrapper.

## Important APIs/Data Structures
The tests use `unique_function<Ret(Args...)>`, move construction, move assignment, assignment from callables, boolean conversion, and invocation with value, lvalue-reference, rvalue-reference, and move-only argument types.

## Control Flow
The suite checks basic lambda invocation and moves, explicit self-move assignment, reset to empty, forwarding of references and `std::unique_ptr`, captured lambdas of varying sizes, move-only callable objects, copy-count behavior, and bool conversion for empty/non-empty wrappers.

## Dependencies
The file includes `unique_function.h` and GoogleTest. It relies on C++ move semantics and standard smart pointers.

## Integration Points
`unique_function` is used where the ORC runtime needs type-erased callbacks but cannot require copyable callables. Its forwarding behavior is important for wrappers that pass ownership or references.

## Risks
The tests do not cover throwing callables, const invocation, small-object optimization, allocator behavior, or invoking an empty wrapper. Copy-count expectations are sensitive to forwarding implementation details.

## Test/Build Signals
Passing tests show that move-only storage and argument forwarding work as intended. Failures would compromise callback ownership, dispatch handlers, and APIs that accept move-only closures.
