# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_uninit.c

## Purpose
This file verifies rejection of uninitialized or invalid register use and missing `R0` initialization before program exit. It is a compact negative test suite for basic verifier read-safety rules.

## Important APIs/Data Structures
The file contains four `SEC("socket")` naked assembly programs annotated with `__description`, `__failure`, `__failure_unpriv`, and expected messages. It includes kernel filter definitions, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h`.

## Control Flow
`read_uninitialized_register` attempts to read from `r2` before it is initialized. `read_invalid_register` references invalid register `r15`. `t_init_r0_before_exit` exits without initializing `r0`. `before_exit_in_all_branches` initializes `r0` only on some paths so the exit state can still have unreadable `R0`.

## Dependencies
The file depends on core verifier register-state initialization rules and invalid-register detection. It also depends on unprivileged-mode diagnostics for pointer comparison in the branching test.

## Integration Points
It integrates with the earliest verifier safety checks for register readability and program exit-state validation. These tests are foundational because later verifier analyses assume unreadable registers are rejected before use.

## Risks
Because the tests are small and direct, the main risk is diagnostic text drift rather than behavioral ambiguity. The branch test must continue to exercise a path where `R0` is not initialized on all exits.

## Test/Build Signals
Expected failures are `R2 !read_ok`, `R15 is invalid`, and `R0 !read_ok`. There are no success cases besides successful compilation of the test object and correct verifier rejection for each section.
