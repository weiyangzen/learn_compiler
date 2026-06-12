# Research: sources/linux/tools/testing/selftests/riscv/cfi/cfi_rv_test.h

## Purpose
This file provides low-level syscall and CSR helpers plus constants shared by the RISC-V CFI and shadow-stack tests.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `SELFTEST_RISCV_CFI_H`, `CHILD_EXIT_CODE_SSWRITE`, `CHILD_EXIT_CODE_SIG_TEST`, `my_syscall5`, `my_syscall3`, `__NR_prctl`, `__NR_map_shadow_stack`, `CSR_SSP`.

## Control Flow
Provides declarations, constants, or inline helpers consumed by companion test C files; runtime control flow is in the includers.

## Dependencies
- headers `<stddef.h>`, `<sys/types.h>`, `"shadowstack.h"`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
