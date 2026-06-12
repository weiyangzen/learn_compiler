# Research: sources/llvm-project/libc/test/integration/startup/linux/main_without_args.cpp

## Purpose
Linux startup test proving startup can call a `main` that takes no arguments.

## Important APIs/data structures
Uses a no-argument `TEST_MAIN` form and integration assertions.

## Control flow
The test enters `main` without `argc`, `argv`, or `envp` and returns success.

## Dependencies
Depends on startup call dispatch and the integration test harness.

## Integration points
Covers compatibility with C/C++ programs that declare `main()` without parameters.

## Risks
Most failures are startup signature or entry ABI problems, not in-file logic.

## Test/build signals
Success is normal process entry and exit through the no-argument test main.
