# Research: sources/linux/tools/testing/selftests/riscv/cfi/shadowstack.h

## Purpose
This file declares the shadow-stack test descriptor and exported test functions used by cfitests.c.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `struct shadow_stack_tests`, `SELFTEST_SHADOWSTACK_TEST_H`, `shadow_stack_fork_test`, `shadow_stack_map_test`, `shadow_stack_protection_test`, `shadow_stack_gup_tests`, `shadow_stack_signal_test`, `execute_shadow_stack_tests`.

## Control Flow
Provides declarations, constants, or inline helpers consumed by companion test C files; runtime control flow is in the includers.

## Dependencies
- headers `<stddef.h>`, `<linux/prctl.h>`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
