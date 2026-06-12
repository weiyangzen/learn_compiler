# Research: sources/linux/tools/testing/selftests/riscv/hwprobe/hwprobe.h

## Purpose
This file declares the local riscv_hwprobe wrapper used by RISC-V hwprobe and vector tests.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `SELFTEST_RISCV_HWPROBE_H`, `riscv_hwprobe`.

## Control Flow
Provides declarations, constants, or inline helpers consumed by companion test C files; runtime control flow is in the includers.

## Dependencies
- headers `<stddef.h>`, `<asm/hwprobe.h>`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
