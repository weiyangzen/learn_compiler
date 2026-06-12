# Research: sources/llvm-project/libcxx/test/libcxx/assertions/modes/hardening_mode_incorrect_value.sh.cpp

## Purpose
This shell/verify test checks that invalid `_LIBCPP_HARDENING_MODE` macro values produce readable compile-time errors.

## Important APIs/Data Structures
The test includes `<cassert>` and uses lit `RUN` lines to invoke `%{verify}` with `_LIBCPP_HARDENING_MODE` set to `42`, `0`, `1`, or defined without a value. Expected errors require the macro to be one of the named hardening constants.

## Control Flow
Each `RUN` line compiles the same file with a different invalid macro definition. The verifier expects the annotated error in each invocation.

## Dependencies
Lit requires verify support and disables modules. The file notes GCC does not support one of the warning suppressions involved in macro redefinition handling.

## Integration Points
It validates libc++ configuration-header validation for hardening mode selection.

## Risks
Poor diagnostics here make hardening misconfiguration difficult to debug. Accidentally accepting boolean-style values could produce surprising assertion behavior.

## Test/Build Signals
Passing means all invalid hardening mode forms are rejected with the intended message.
