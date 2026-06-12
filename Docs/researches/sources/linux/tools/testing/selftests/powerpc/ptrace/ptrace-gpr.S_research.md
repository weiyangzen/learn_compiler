# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-gpr.S

## Purpose
Supplies the tracee assembly loop that loads known GPR/FPR values, waits for ptrace modification, then stores registers back for validation.

## Important APIs/Data Structures
- Important functions/entry points: `gpr_child_loop()`.
- Important macros/constants: `GPR_SIZE`, `FIRST_GPR`, `NUM_GPRS`, `STACK_SIZE`.

## Control Flow
Assembly routines set up known register or memory-access points and expose labels where ptrace/perf tests can stop or count accesses.

## Dependencies
- Direct includes: `"basic_asm.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `basic_asm.h`.
- Depends on PowerPC assembler syntax and local copied kernel assembly macros.

## Integration Points
- The file participates in the ptrace selftest directory build and may link with shared harness, utils, reg helpers, pkey helpers, or assembly tracee code.

## Risks
- ptrace and hardware-breakpoint behavior varies by CPU debug feature availability, kernel permissions, and 32/64-bit ABI details.

## Test/Build Signals
- Assembly build signal is successful assembly/link against the local PowerPC selftest macro headers and correct symbol export to C callers.
