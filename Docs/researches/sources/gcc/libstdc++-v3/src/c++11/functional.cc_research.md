# Research: sources/gcc/libstdc++-v3/src/c++11/functional.cc

## Purpose
This file provides the out-of-line throw helper and `what()` implementation for `<functional>`'s `bad_function_call`. It is a small runtime support unit for `std::function`.

## Important APIs/Data Structures
The defined symbols are `__throw_bad_function_call()`, `bad_function_call::~bad_function_call() noexcept`, and `bad_function_call::what() const noexcept`. The exception text is the fixed literal `"bad_function_call"`.

## Control Flow
`__throw_bad_function_call` immediately throws or aborts with `bad_function_call()`. The destructor is defaulted and `what()` is a constant return with no state-dependent behavior.

## Dependencies
The file includes `<functional>` and `<bits/functexcept.h>`. It depends on the standard exception machinery but owns no data structures of its own.

## Integration Points
These definitions are reached when an empty `std::function` is invoked and the implementation needs to raise the standard exception. They therefore sit on a hot error path for one of the most commonly used callable wrappers.

## Risks
The logic is simple, so the only realistic risks are symbol visibility or ABI drift in the exception type. Any change to the exception text would be user-visible through `what()`.

## Test/Build Signals
Validation is straightforward: invoking an empty `std::function` should throw `bad_function_call`, and `what()` should return the expected stable message. Link success is also important because these symbols are out-of-line.
