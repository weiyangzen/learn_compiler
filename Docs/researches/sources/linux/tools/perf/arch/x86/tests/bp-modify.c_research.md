# Research: sources/linux/tools/perf/arch/x86/tests/bp-modify.c

## Purpose
- Validates x86 ptrace hardware breakpoint modification semantics used by perf and debugger-facing behavior.

## Important APIs/Data Structures
- `test__bp_modify()` runs two breakpoint modification subtests.
- `spawn_child()` creates a tracee that stops for ptrace and then executes `bp_1()`.
- `bp_modify1()` changes a hardware breakpoint from `bp_2` to `bp_1` and expects `bp_1` to trap.
- `bp_modify2()` attempts to change a breakpoint to an invalid address and expects the original `bp_1` breakpoint to remain active.

## Control Flow
- Each subtest forks a tracee, waits for it to stop, writes debug registers with `PTRACE_POKEUSER`, continues the child, reads RIP with `PTRACE_PEEKUSER`, and detaches.
- The test passes only when RIP matches the expected `bp_1` address in both scenarios.

## Dependencies
- Depends on x86 debug registers through ptrace user offsets and `struct user_regs_struct::rip`.
- Requires ptrace permission and hardware breakpoint support.

## Integration Points
- Registered in the x86 architecture tests on x86_64 builds.
- Covers kernel ptrace behavior that perf breakpoint users rely on indirectly.

## Risks
- Ptrace restrictions, seccomp, or container policies can fail the test independently of kernel breakpoint correctness.
- Address comparisons assume non-PIE/function pointer values are comparable in the tracee context after fork.

## Test/Build Signals
- Build signal is successful x86_64 perf test compilation.
- Runtime signal is both `TEST_ASSERT_VAL` checks passing in `test__bp_modify()`.
