# Research: sources/linux/tools/testing/selftests/riscv/hwprobe/hwprobe.c

## Purpose
This file smoke-tests the riscv_hwprobe syscall wrapper by querying supported key/value pairs for the current CPU set.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `main`.

## Control Flow
Constructs riscv_hwprobe key/value pairs, invokes the local syscall wrapper, and reports whether the kernel returned usable values for the queried keys.

## Dependencies
- headers `"hwprobe.h"`, `"kselftest.h"`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
