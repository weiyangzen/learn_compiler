# Research: sources/llvm-project/lldb/test/API/linux/aarch64/fpmr/main.c

## Purpose

This C inferior program exercises AArch64 FPMR register access for LLDB. It writes a known FPMR value, gives the debugger a breakpoint location to read and replace it, then verifies that the new debugger-written value is visible to the process.

## Important APIs/Data Structures

The file defines fallback `HWCAP2_FPMR`, `get_fpmr()`, `set_fpmr(uint64_t)`, `original_fpmr`, `expr_func()`, and `main()`. `get_fpmr` and `set_fpmr` use inline assembly for system register `s3_3_c4_c4_2`. `getauxval(AT_HWCAP2)` gates execution on hardware support.

## Control Flow

`main()` exits with `1` if FPMR is unsupported. It writes `original_fpmr`, stops at the line where `new_fpmr = get_fpmr()` is read by LLDB, then compares that value to the expected inverted pattern. If LLDB failed to write the expected value, it traps; otherwise it exits `0`. `expr_func()` restores the original value and is called by LLDB expression evaluation to test register save/restore.

## Dependencies

The program depends on Linux auxv definitions, AArch64 system-register assembly support, and compiler acceptance of the numeric system-register encoding. It includes `stdint.h`, `sys/auxv.h`, and `asm/hwcap.h`.

## Integration Points

`TestAArch64LinuxFPMR.py` builds this file, sets a breakpoint on the marker comment, reads `fpmr`, writes a new value, calls `expr_func()` through LLDB, and continues the inferior to verify process-visible state.

## Risks

Running on a kernel or CPU without FPMR returns early and must be skipped by the test. The system-register encoding is architecture-specific and will not compile for non-AArch64 targets. Floating-point behavior is intentionally not exercised, so the test covers register transport rather than FPMR semantic effects.

## Test and Build Signals

Build success requires AArch64 inline assembly support. Runtime success is exit status `0` after LLDB writes `((uint64_t)0b010101 << 32) | 0b010`; failure to observe that value triggers `__builtin_trap()`.
