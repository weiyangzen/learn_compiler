# Research: sources/llvm-project/libunwind/test/signal_unwind.pass.cpp

## Purpose

This test ensures `_Unwind_Backtrace` can unwind from a POSIX signal handler back to the program's main function on supported architectures.

## Important APIs and Data Structures

It uses POSIX `signal`, `kill`, `getpid`, `_Unwind_Backtrace`, `_Unwind_GetIP`, and function-bound helper macros for `main_func`.

## Control Flow

`main_func` installs `signal_handler` for `SIGUSR1` and sends the signal to itself. The handler calls `_Unwind_Backtrace`; the callback exits successfully when the IP is within `main_func`, otherwise unwinding continues. If the handler returns without finding the frame, it exits with failure.

## Dependencies

The test requires AArch64, LoongArch64, RISC-V64, s390x, or x86_64 and excludes Windows. It is expected-fail under MSAN and musl because of signal trampoline unwind-info limitations.

## Integration Points

It covers signal-trampoline unwinding, `_Unwind_Backtrace`, architecture register restoration from signal contexts, and helper function bounds.

## Risks

Signal trampoline unwind info is libc/kernel dependent. Asynchronous signal frames can vary across OS versions. The test avoids depending on exact intermediate frames.

## Test and Build Signals

Passing exits from the callback with status 0. Returning `-2`, `_Exit(-1)`, or assertion-like failure indicates inability to unwind through the signal frame.
