# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-gpr.h

## Purpose
Defines expected GPR/FPR constants and validation helpers for ptrace-gpr.c.

## Important APIs/Data Structures
- Important functions/entry points: `validate_gpr()`, `validate_fpr()`, `validate_fpr_double()`.
- Important macros/constants: `GPR_1`, `GPR_2`, `GPR_3`, `GPR_4`, `FPR_1`, `FPR_2`, `FPR_3`, `FPR_4`, `FPR_1_REP`, `FPR_2_REP`, `FPR_3_REP`, `FPR_4_REP`.

## Control Flow
Tests fork a child or create workload threads, attach or configure perf/ptrace state, drive watched memory/register operations, then validate observed stops, counts, or saved register/core state.

## Dependencies
- No external runtime dependency is declared in this file beyond being includable by the surrounding selftest build.

## Integration Points
- The file participates in the ptrace selftest directory build and may link with shared harness, utils, reg helpers, pkey helpers, or assembly tracee code.

## Risks
- ptrace and hardware-breakpoint behavior varies by CPU debug feature availability, kernel permissions, and 32/64-bit ABI details.

## Test/Build Signals
- Header build signal is successful inclusion by its companion C/assembly tests without duplicate definitions or missing macros.
