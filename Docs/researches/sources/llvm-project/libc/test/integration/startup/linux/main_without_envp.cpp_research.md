# Research: sources/llvm-project/libc/test/integration/startup/linux/main_without_envp.cpp

## Purpose
Linux startup test proving startup can call a `main` that accepts `argc` and `argv` but not `envp`.

## Important APIs/data structures
Uses `TEST_MAIN(int argc, char **argv)` and integration assertions.

## Control flow
Startup invokes the two-argument main signature and the test returns success after basic entry validation.

## Dependencies
Depends on Linux startup argument dispatch and the integration harness.

## Integration points
Checks a common `main` signature variant in libc startup code.

## Risks
Failures imply startup invocation/signature handling issues rather than functional libc APIs.

## Test/build signals
Normal entry into the two-argument `TEST_MAIN` and clean exit are the signals.
