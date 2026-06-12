# Research: sources/llvm-project/libunwind/test/aix_signal_unwind.pass.sh.S

## Purpose

This AIX test verifies that `_Unwind_Backtrace` can walk from a signal handler through frames where the faulting function omits either link-register save or stack back-chain storage.

## Important APIs and Data Structures

The C++ portion uses `_Unwind_Backtrace`, `_Unwind_GetIP`, AIX `tbtable`, signal handling, and arrays of expected/obtained function names. The assembly portion defines `abc` with explicit AIX csects, traceback-table bytes, a `badp` data symbol, and 32-bit/64-bit variants.

## Control Flow

Lit builds and runs two variants. In the C++ variant `abc` faults without saving LR. In the mixed assembly variant `abc` faults without storing a back chain. The signal handler backtraces, converts PCs to traceback-table names, compares the sequence `handler`, `abc`, `bar`, `foo`, `main`, `__start`, then exits successfully.

## Dependencies

The test requires AIX, AIX assembler csect syntax, `<sys/debug.h>`, POSIX signals, and libunwind traceback-table support. It depends on both C++ and assembly compilation paths from lit.

## Integration Points

It validates AIX-specific unwinding and name recovery, including logic related to `Unwind_AIXExtras.cpp` and `_LIBUNWIND_SUPPORT_TBTAB_UNWIND`.

## Risks

The handcrafted traceback table must match AIX ABI encoding exactly. Signal-frame and fault behavior can vary by platform mode. The expected `__start` frame makes the test sensitive to startup/runtime layout.

## Test and Build Signals

Passing requires both lit RUN lines to compile, link, execute, and satisfy all assertions. Failures indicate broken AIX signal unwinding, traceback-table parsing, or assembly compatibility.
