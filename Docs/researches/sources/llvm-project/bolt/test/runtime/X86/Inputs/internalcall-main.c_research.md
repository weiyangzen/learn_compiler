# Research: sources/llvm-project/bolt/test/runtime/X86/Inputs/internalcall-main.c

## Purpose
This C harness calls assembly helpers that return internal callback addresses, exercising BOLT's handling of calls into the middle of functions.

## Important APIs and Data Structures
Important types and APIs are `FP`, `getCallback()`, `getCallback2()`, `getCallback3()`, and `main()`. `main` invokes each returned function pointer and prints the result.

## Control Flow
At runtime each helper returns a callback address from `internalcall.S`; `main` calls through it and prints three case results.

## Dependencies
It depends on the companion assembly file and standard I/O.

## Integration Points
It integrates with BOLT internal-call tests that need a C entry point around unusual assembly control flow.

## Risks
Changing print formats or helper names breaks parent checks. Function pointer calls must remain indirect to exercise the intended path.

## Test/Build Signals
Signals are parent tests seeing three `Case N` outputs with expected hexadecimal callback values.
