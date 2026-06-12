# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.bind.partial/bind_front.nttp.verify.cpp

## Purpose
Negative compile test for the C++26 NTTP `std::bind_front` mandates.

## Important APIs/Data Structures
The file defines `AnyArgs` and uses `std::bind_front<AnyArgs{}>` plus null function/member pointer NTTPs to trigger mandate failures.

## Control Flow
`test` forms invalid wrappers for non-constructible bound arguments, non-move-constructible stored arguments, and null pointer or member-pointer callables. Expected diagnostics document the required static assertion failures.

## Dependencies
Direct includes are `<functional>`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This validates libc++ constraint enforcement for the new template-callable bind-front overload.

## Risks
Incorrect mandate enforcement could allow wrappers with unusable stored state or null call targets, moving errors from construction time to invocation time.

## Test/Build Signals
Lit/build annotations: `REQUIRES: std-at-least-c++26`. This is a negative compile test using `expected-error` comments; success means the compiler rejects the marked constructs with the expected diagnostics.
