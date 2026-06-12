# Research: sources/llvm-project/libunwind/test/unwind_leaffunction.pass.cpp

## Purpose

This test ensures libunwind can unwind from a trap in a leaf function where the return address points near the faulting instruction.

## Important APIs and Data Structures

It uses POSIX signals, `_Unwind_Backtrace`, `_Unwind_GetIP`, `__builtin_trap`, and function-bound helper macros for `main_func`.

## Control Flow

`main_func` installs handlers for `SIGTRAP` and `SIGILL`, then calls `crashing_leaf_func(1)`. The leaf function conditionally traps. The signal handler invokes backtrace and exits successfully when the callback reaches `main_func`.

## Dependencies

The test requires AArch64, LoongArch64, RISC-V64, s390x, or x86_64 and excludes Windows. It is expected-fail under MSAN and musl.

## Integration Points

It exercises signal unwinding, PC adjustment around trap/return-address locations, and leaf-frame handling.

## Risks

Trap signal choice varies by architecture. If the trap is the first instruction or the compiler removes the return path, unwinders that decrement PC can misidentify the frame; the test structure avoids that.

## Test and Build Signals

Passing exits from the backtrace callback with status 0. Failure to reach `main_func` or signal handling issues produce failure status.
