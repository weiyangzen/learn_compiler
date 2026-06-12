# Research: sources/linux/tools/testing/selftests/riscv/cfi/cfitests.c

## Purpose
This file is the RISC-V CFI test entry point; it verifies landing-pad and shadow-stack enablement, tests ptrace CFI regsets, installs SIGSEGV handling, and runs shadow-stack subtests.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `CFI_ENABLE_MASK`, `sigsegv_handler`, `register_signal_handler`, `ptrace`, `cfi_ptrace_test`, `main`.

## Control Flow
Starts by checking CFI and shadow-stack prctl status, installs SIGSEGV handling, forks a traced child for ptrace CFI regset checks, clears ELP state, resumes the child, then calls execute_shadow_stack_tests.

## Dependencies
- headers `"../../kselftest.h"`, `<sys/signal.h>`, `<asm/ucontext.h>`, `<linux/prctl.h>`, `<errno.h>`, `<linux/ptrace.h>`, `<sys/wait.h>`, `<linux/elf.h>`, `<sys/uio.h>`, `<asm-generic/unistd.h>`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
