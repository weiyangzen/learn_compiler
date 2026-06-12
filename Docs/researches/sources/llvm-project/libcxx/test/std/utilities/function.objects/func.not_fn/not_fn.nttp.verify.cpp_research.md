# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.not_fn/not_fn.nttp.verify.cpp

## Purpose
Negative compile test for the C++26 NTTP `std::not_fn` null callable mandate.

## Important APIs/Data Structures
The file uses `std::not_fn` with null function pointer, null member data pointer, and null member function pointer template arguments, plus a dummy `X` type.

## Control Flow
`test` forms each invalid wrapper and marks the expected static assertion diagnostic that the callable template argument cannot be null.

## Dependencies
Direct includes are `<functional>`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This validates construction-time safety for NTTP call wrappers before invocation is possible.

## Risks
Allowing null call targets would create wrappers that compile but have undefined or unusable behavior at call time.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20, c++23`. This is a negative compile test using `expected-error` comments; success means the compiler rejects the marked constructs with the expected diagnostics.
