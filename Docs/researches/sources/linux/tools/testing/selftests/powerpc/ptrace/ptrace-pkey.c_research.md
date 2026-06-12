# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-pkey.c

## Purpose
Checks ptrace access policy for PowerPC protection-key registers AMR, IAMR, and UAMOR. This file has 306 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `child`, `parent`, `ptrace_pkey`, `main`. Data structures: `shared_info`, `child_sync`, `shared_info`.

## Control Flow
`main()` registers the named case with `test_harness`; forks a child process so parent and child can coordinate the kernel-visible state under test; uses shared memory or synchronization fields to order parent and child observations; stops the tracee and performs ptrace register or breakpoint operations before resuming it.

## Dependencies
Explicit includes/imports: `ptrace.h`, `child.h`, `pkeys.h`. Additional dependencies: PowerPC ptrace regsets and the local `utils`/register helper layer.

## Integration Points
Integrates with the PowerPC kselftest ptrace suite, kernel ptrace regset implementations, and child/parent synchronization patterns used to observe live or checkpointed register state.

## Risks
ptrace behavior is sensitive to exact stop state, regset sizes, and PowerPC kernel feature support; parent/child synchronization must avoid races and must clean up children and IPC resources on failure.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration.
