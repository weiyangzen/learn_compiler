# Research: sources/linux/tools/testing/selftests/riscv/vector/vstate_exec_nolibc.c

## Purpose
This file is the nolibc exec child used by vector state inheritance tests to report whether vector state is inherited across exec as expected.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `THIS_PROGRAM`, `main`.

## Control Flow
Coordinates an exec-boundary vector-state check: the harness launches a child or nolibc program, the child inspects vector registers/state, and the exit code reports pass, skip, or failure.

## Dependencies
- headers `<linux/wait.h>`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
