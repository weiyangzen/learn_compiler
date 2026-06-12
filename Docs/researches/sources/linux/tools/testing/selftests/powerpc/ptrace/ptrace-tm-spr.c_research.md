# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-tm-spr.c

## Purpose
Exercises ptrace access to transactional memory checkpointed and live register state. This file has 164 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `validate_tm_spr`, `tm_spr`, `trace_tm_spr`, `ptrace_tm_spr`, `main`. Data structures: `shared`, `tm_spr_regs`, `shared`. Key macros/constants: `TM_KVM_SCHED`.

## Control Flow
`main()` registers the named case with `test_harness`; forks a child process so parent and child can coordinate the kernel-visible state under test; uses shared memory or synchronization fields to order parent and child observations; stops the tracee and performs ptrace register or breakpoint operations before resuming it; installs signal handlers to inspect or perturb ucontext and restart behavior; enters transactional memory paths and checks abort or checkpointed state.

## Dependencies
Explicit includes/imports: `ptrace.h`, `tm.h`. Additional dependencies: PowerPC ptrace regsets and the local `utils`/register helper layer.

## Integration Points
Integrates with the PowerPC kselftest ptrace suite, kernel ptrace regset implementations, and child/parent synchronization patterns used to observe live or checkpointed register state.

## Risks
ptrace behavior is sensitive to exact stop state, regset sizes, and PowerPC kernel feature support; HTM availability varies by processor, compatibility mode, and synthetic TM behavior; signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations; parent/child synchronization must avoid races and must clean up children and IPC resources on failure.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.
