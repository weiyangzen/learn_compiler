# Research: sources/linux/tools/testing/selftests/powerpc/switch_endian/common.h

## Purpose
Shared syscall number and PowerPC assembly includes for the switch-endian test. This file has 7 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Key macros/constants: `__NR_switch_endian`.

## Control Flow
The header has no standalone runtime path. Callers include it to obtain constants, prototypes, inline helpers, or validation routines that are executed from neighboring tests.

## Dependencies
Explicit includes/imports: `ppc-asm.h`, `asm/unistd.h`. Additional dependencies: PowerPC assembler macros and the `switch_endian` syscall number.

## Integration Points
Integrates as a low-level assembly kselftest where generated reversed instruction bytes and common syscall definitions must match the PowerPC endian-switch ABI.

## Risks
main risk is architecture drift: constants, syscall numbers, or helper prototypes must remain aligned with kernel headers and the local harness.

## Test/Build Signals
Build success of including tests is the primary signal; there is no standalone binary for this header.
