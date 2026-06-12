# Research: sources/linux/tools/testing/selftests/arm64/abi/ptrace.c

## Purpose
This kselftest verifies selected arm64 ptrace regsets, including TLS/TPIDR values and hardware debug register metadata.

## Important APIs/Data Structures
It uses `PTRACE_TRACEME`, `PTRACE_GETREGSET`, `PTRACE_SETREGSET`, `PTRACE_GETSIGINFO`, `PTRACE_CONT`, `NT_ARM_TLS`, `NT_ARM_HW_WATCH`, `NT_ARM_HW_BREAK`, `struct user_hwdebug_state`, `struct iovec`, and kselftest helpers.

## Control Flow
`main()` forks. The child requests tracing and stops itself. The parent waits for the expected stop, tests reading/writing one TPIDR, optionally tests TPIDR2 behavior depending on returned regset length and SME availability, reads watchpoint/breakpoint debug state, then kills the child and prints counts.

## Dependencies
The test depends on ptrace support, arm64 regset definitions, auxv HWCAP2 for SME detection, and process-control syscalls.

## Integration Points
Built as the `ptrace` ABI selftest. It validates kernel/user ABI surfaces consumed by debuggers.

## Risks
The parent loop must distinguish real SIGSTOP from group-stop behavior. TPIDR2 expectations differ between SME and non-SME systems, so incorrect feature detection can create false failures.

## Test/Build Signals
It plans 11 tests. Failures identify specific regset operations such as `read_tpidr_one`, `tpidr2_read`, `read_NT_ARM_HW_WATCH`, or debug architecture checks.
