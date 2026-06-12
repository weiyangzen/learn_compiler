# Research: sources/linux/tools/testing/selftests/riscv/vector/v_helpers.c

## Purpose
This file implements RISC-V vector feature probing, vector register length discovery, and fork/exec launch helpers shared by vector tests.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `is_xtheadvector_supported`, `is_vector_supported`, `get_vr_len`, `launch_test`.

## Control Flow
Queries hwprobe extension bits, reads vector length using standard or T-Head vector instructions, forks, execves the requested child program with compact argv flags, waits, and maps abnormal exits to errors.

## Dependencies
- headers `"../hwprobe/hwprobe.h"`, `<asm/vendor/thead.h>`, `<stdbool.h>`, `<stdlib.h>`, `<stdio.h>`, `<unistd.h>`, `<sys/wait.h>`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
