# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-perf-asm.S

## Purpose
Defines small assembly tracee routines and labels used by ptrace/perf hardware-breakpoint interaction tests.

## Important APIs/Data Structures
- Important functions/entry points: `same_watch_addr_child()`, `perf_then_ptrace_child()`.
- Uses ptrace request paths and PowerPC debug/register structures to inspect or modify tracee state.

## Control Flow
Assembly routines set up known register or memory-access points and expose labels where ptrace/perf tests can stop or count accesses.

## Dependencies
- Direct includes: `<ppc-asm.h>`.
- Depends on PowerPC assembler syntax and local copied kernel assembly macros.

## Integration Points
- The file participates in the ptrace selftest directory build and may link with shared harness, utils, reg helpers, pkey helpers, or assembly tracee code.

## Risks
- ptrace and hardware-breakpoint behavior varies by CPU debug feature availability, kernel permissions, and 32/64-bit ABI details.

## Test/Build Signals
- Assembly build signal is successful assembly/link against the local PowerPC selftest macro headers and correct symbol export to C callers.
