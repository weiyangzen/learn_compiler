# Research: sources/linux/include/linux/rodata_test.h

## Purpose
This header exposes the optional read-only data protection self-test hook.

## Important APIs/Data Structures
The only API is `rodata_test()`. It is declared when `CONFIG_DEBUG_RODATA_TEST` is enabled and compiled as an inline no-op otherwise.

## Control Flow
Callers can invoke `rodata_test()` unconditionally. Enabled builds run the external test implementation; disabled builds compile the call away.

## Dependencies
The file only depends on the `CONFIG_DEBUG_RODATA_TEST` configuration symbol and the external implementation of `rodata_test()`.

## Integration Points
Architecture or init self-test code can call this hook to validate that kernel rodata has been marked read-only.

## Risks
The disabled stub can hide missing test coverage. Enabled implementations are expected to deliberately probe memory protection, so they must only run in appropriate debug/test contexts.

## Test/Build Signals
Build with `CONFIG_DEBUG_RODATA_TEST=y` to require the implementation symbol and without it to verify the stub. Runtime signal is successful rodata protection test execution without unexpected faults.
