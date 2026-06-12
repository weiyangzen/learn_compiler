# Research: sources/linux/tools/testing/selftests/x86/ptrace_syscall.c

## Purpose
Verifies ptrace reporting and syscall-restart behavior for native and compat x86 syscall paths, including int80 and 32-bit vsyscall entry variants.

## Important APIs/Data Structures
Defines `struct syscall_args32`, external helpers `sys32_helper` and `int80_and_ret`, helpers `do_full_int80()`, `do_full_vsyscall32()`, `wait_trap()`, signal setup helpers, and test drivers `test_sys32_regs()`, `test_ptrace_syscall_restart()`, and `test_restart_under_ptrace()`.

## Control Flow
The program forks tracees, arranges syscall-stop tracing with `PTRACE_SYSCALL`, validates register snapshots around 32-bit syscall entry, and then exercises interrupted/restarted syscalls under ptrace. Parent and child coordinate with waits, signal delivery, ignored handlers, and ptrace options until all restart cases are observed.

## Dependencies
Uses Linux ptrace, wait, syscall, signal, user-register, and errno APIs plus the 32-bit assembly helper in `raw_syscall_helper_32.S` for compat syscall setup.

## Integration Points
Covers kernel syscall entry/exit tracing, compat register translation, restartable syscall machinery, and signal interruption behavior visible to debuggers.

## Risks
Fragile across architectures, libc header differences, unavailable 32-bit support, and ptrace stop ordering; incorrect signal masking or wait status decoding can hide real kernel regressions.

## Test/Build Signals
Success requires no accumulated `nerrs` and all child exits/wait stops matching expected ptrace traps; build links against the raw 32-bit helper when compat tests are enabled.
