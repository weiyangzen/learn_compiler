# Research: sources/llvm-project/libunwind/test/forceunwind.pass.cpp

## Purpose

This test validates `_Unwind_ForcedUnwind`, including the stop callback contract and walking until a known main-function frame is reached.

## Important APIs and Data Structures

It uses `_Unwind_Exception`, `_Unwind_ForcedUnwind`, `_Unwind_GetIP`, `_Unwind_Action`, `_UA_FORCE_UNWIND`, and function-bound helper macros. EHABI builds treat `_Unwind_Exception` as an alias for the ARM control block and initialize a mock exception class.

## Control Flow

`main_func` calls `foo`, which prepares an exception object and invokes `_Unwind_ForcedUnwind` with `stop`. The stop callback asserts version, action flags, exception object, and stop parameter, then exits successfully once the IP falls within `main_func`.

## Dependencies

The test excludes AIX and Windows and is expected-fail with MSAN. It depends on POSIX-style process exit and valid function-bound symbols.

## Integration Points

It covers phase-two/forced-unwind control flow, stop callback invocation, and frame traversal through the unwind runtime.

## Risks

Frame counts and top frames vary by platform, so the helper-bounded exit is essential. EHABI object setup must remain compatible with libunwind's expectations.

## Test and Build Signals

Passing exits from the stop callback with status 0. Returning from `main` with `-2`, assertion failures, or callback contract mismatches indicate regressions.
