# Research: sources/linux/tools/testing/selftests/riscv/abi/pointer_masking.c

## Purpose
This file validates the RISC-V pointer masking ABI across PMLEN negotiation, userspace dereferences, fork/exec behavior, and tagged-address ABI sysctl behavior.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `PR_PMLEN_SHIFT`, `PR_PMLEN_MASK`, `sigsegv_handler`, `valid_pmlen`, `test_pmlen`, `set_tagged_addr_ctrl`, `test_dereference_pmlen`, `test_dereference`, `execve_child_sigsegv_handler`, `execve_child`, `test_fork_exec`, `pwrite_wrapper`, `test_tagged_addr_abi_sysctl`, `test_tagged_addr_abi_pmlen`.

## Control Flow
Runs subtests in sequence from main: detect supported PMLEN values through prctl, test valid/invalid tagged dereferences under SIGSEGV recovery, test fork and exec reset behavior, and exercise tagged-address sysctl/ABI cases.

## Dependencies
- headers `<errno.h>`, `<fcntl.h>`, `<setjmp.h>`, `<signal.h>`, `<stdbool.h>`, `<sys/prctl.h>`, `<sys/wait.h>`, `<unistd.h>`, `"kselftest.h"`.
- RISC-V kernel UAPI headers, hwprobe/prctl/ptrace syscalls, and kselftest harness where included.

## Integration Points
- RISC-V selftest subdirectory Makefiles, kselftest harness, kernel UAPI for prctl/ptrace/hwprobe/sigreturn/vector state, and architecture-specific compiler flags.

## Risks
- depends on riscv64 hardware/kernel support and matching toolchain/UAPI headers; unsupported extensions should skip rather than fail.
- fork/ptrace/signal timing and child exit-code conventions must remain synchronized with assertions.

## Test/Build Signals
- built/run through RISC-V selftest Makefiles; success is kselftest pass/skip/fail output or child exit status for nolibc helpers.
