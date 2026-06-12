# Research: sources/linux/tools/testing/selftests/powerpc/pmu/loop.S

## Purpose
Defines deterministic PowerPC assembly loops used by PMU tests to execute known instruction streams.

## Important APIs/Data Structures
- Important functions/entry points: `thirty_two_instruction_loop()`, `thirty_two_instruction_loop_with_ll_sc()`.

## Control Flow
Assembly loops branch through fixed instruction blocks until the requested loop counter reaches zero, then return to C callers.

## Dependencies
- Direct includes: `<ppc-asm.h>`.
- Depends on PowerPC assembler syntax and local copied kernel assembly macros.

## Integration Points
- Integration is by inclusion from companion selftest sources in the listed subset.

## Risks
- Primary risk is silent drift between copied selftest helper definitions and the kernel/user ABI assumptions they model.

## Test/Build Signals
- Assembly build signal is successful assembly/link against the local PowerPC selftest macro headers and correct symbol export to C callers.
