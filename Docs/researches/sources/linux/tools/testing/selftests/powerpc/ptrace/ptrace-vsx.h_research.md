# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-vsx.h

## Purpose
Defines VSX/VMX vector register layout checks and load/store helper prototypes for ptrace vector tests. This file has 123 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `validate_vsx`, `validate_vmx`, `compare_vsx_vmx`, `load_vsx_vmx`, `loadvsx`, `storevsx`. Key macros/constants: `VEC_MAX`, `VSX_MAX`, `VMX_MAX`.

## Control Flow
The header has no standalone runtime path. Callers include it to obtain constants, prototypes, inline helpers, or validation routines that are executed from neighboring tests.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: PowerPC ptrace regsets and the local `utils`/register helper layer.

## Integration Points
Integrates with the PowerPC kselftest ptrace suite, kernel ptrace regset implementations, and child/parent synchronization patterns used to observe live or checkpointed register state.

## Risks
main risk is architecture drift: constants, syscall numbers, or helper prototypes must remain aligned with kernel headers and the local harness.

## Test/Build Signals
Build success of including tests is the primary signal; there is no standalone binary for this header.
