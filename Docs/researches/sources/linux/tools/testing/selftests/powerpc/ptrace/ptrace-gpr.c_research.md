# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-gpr.c

## Purpose
Tests ptrace read/write access to GPRs and FPRs using GETREGS, GETFPREGS, SETREGS, SETFPREGS, and PEEKUSR-style helper paths.

## Important APIs/Data Structures
- Important functions/entry points: `child()`, `trace_gpr()`, `rand_reg()`, `ptrace_gpr()`, `main()`.
- Uses ptrace request paths and PowerPC debug/register structures to inspect or modify tracee state.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. Tests fork a child or create workload threads, attach or configure perf/ptrace state, drive watched memory/register operations, then validate observed stops, counts, or saved register/core state. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `"ptrace.h"`, `"ptrace-gpr.h"`, `"reg.h"`, `<time.h>`.
- Local dependencies stay within the PowerPC selftest support layer, notably `ptrace.h`, `ptrace-gpr.h`, `reg.h`.

## Integration Points
- Integrates with the PowerPC selftest harness through `test_harness(...)`, producing standard pass/fail/skip results.
- The file participates in the ptrace selftest directory build and may link with shared harness, utils, reg helpers, pkey helpers, or assembly tracee code.

## Risks
- Process tests are sensitive to synchronization errors and must clean up children on early failure paths.
- ptrace and hardware-breakpoint behavior varies by CPU debug feature availability, kernel permissions, and 32/64-bit ABI details.

## Test/Build Signals
- Runtime signal is the executable returning the selftest harness or local test status from `main()`.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.
