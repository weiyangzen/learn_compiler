# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-perf-hwbreak.c

## Purpose
Tests ordering and interaction between perf hardware watchpoints and PowerPC ptrace hardware breakpoints. This file has 445 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `same_watch_addr_child`, `perf_then_ptrace_child`, `sys_ptrace`, `ptrace_traceme`, `ptrace_getregs`, `ptrace_setregs`, `ptrace_cont`, `ptrace_singlestep`, `ppc_ptrace_gethwdbginfo`, `ppc_ptrace_sethwdbg`, `ppc_ptrace_delhwdbg`, `ptrace_getreg_pc`, `ptrace_setreg_pc`, `perf_event_open`, `perf_user_event_attr_set`, `perf_watchpoint_open`, `perf_read_counter`, `ppc_ptrace_init_breakpoint`. Data structures: `pt_regs`, `pt_regs`, `perf_event_attr`, `ppc_debug_info`, `ppc_hw_breakpoint`, `ppc_hw_breakpoint`.

## Control Flow
`main()` registers the named case with `test_harness`; forks a child process so parent and child can coordinate the kernel-visible state under test; stops the tracee and performs ptrace register or breakpoint operations before resuming it; installs signal handlers to inspect or perturb ucontext and restart behavior; programs perf events and reads counters around the workload.

## Dependencies
Explicit includes/imports: `asm/unistd.h`, `linux/hw_breakpoint.h`, `linux/ptrace.h`, `memory.h`, `stdlib.h`, `sys/wait.h`, `utils.h`. Additional dependencies: PowerPC ptrace regsets and the local `utils`/register helper layer.

## Integration Points
Integrates with the PowerPC kselftest ptrace suite, kernel ptrace regset implementations, and child/parent synchronization patterns used to observe live or checkpointed register state.

## Risks
ptrace behavior is sensitive to exact stop state, regset sizes, and PowerPC kernel feature support; perf counter availability, privilege policy, and PMU event choice can change measured results; signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations; parent/child synchronization must avoid races and must clean up children and IPC resources on failure.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. Counter deltas are part of the correctness signal, not just performance measurements.
