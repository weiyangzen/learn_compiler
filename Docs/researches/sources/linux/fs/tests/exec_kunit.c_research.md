# Research: sources/linux/fs/tests/exec_kunit.c

## Purpose
This KUnit test validates `bprm_stack_limits()`, especially argument/environment pointer accounting, stack-limit clamping, and overflow rejection during exec setup.

## Important APIs/data structures
The file defines `struct bprm_stack_limits_result`, embedding a `struct linux_binprm`, an expected return code, and an expected `argmin`. The static `bprm_stack_limits_results[]` table covers negative counts, maximum counts, 32-bit overflow-style counts, pathological `p`, zero stack limits, `ARG_MAX`, `_STK_LIM`, and pointer-count boundary cases.

## Control flow
`exec_test_bprm_stack_limits()` first checks constants `_STK_LIM`, `ARG_MAX`, and `MAX_ARG_STRINGS`. It then iterates the table, copies the prepared `linux_binprm`, calls `bprm_stack_limits()`, and checks the return code for every case. Under `CONFIG_MMU`, it also checks `bprm.argmin` against the expected limit.

## Dependencies
The test depends on KUnit, exec internals that expose `bprm_stack_limits()`, `struct linux_binprm`, constants from exec and memory sizing headers, and conditional `CONFIG_MMU` behavior.

## Integration points
The suite is named `"exec"` and exercises argument-stack limit logic used during `execve()`. It is regression coverage for security-sensitive overflow and resource-limit handling.

## Risks
The test has architecture sensitivity through pointer size, `CONFIG_MMU`, and unsigned long arithmetic. It does not execute a full `execve()` path, so it isolates limit math rather than covering copying strings or mapping the final stack.

## Test/build signals
Passing KUnit output confirms expected rejections for invalid counts and expected `argmin` calculations for accepted cases. Build failures can indicate changed visibility of exec internals or constants.
