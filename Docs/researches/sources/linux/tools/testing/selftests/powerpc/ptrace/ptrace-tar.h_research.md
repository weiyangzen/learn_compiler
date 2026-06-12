# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace-tar.h

## Purpose
Defines TAR/PPR/DSCR test constants and validation helpers used by live and transactional ptrace TAR tests. This file has 46 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `validate_tar_registers`. Key macros/constants: `TAR_1`, `TAR_2`, `TAR_3`, `TAR_4`, `TAR_5`, `DSCR_1`, `DSCR_2`, `DSCR_3`, `DSCR_4`, `DSCR_5`, `PPR_1`, `PPR_2`, `PPR_3`, `PPR_4`.

## Control Flow
The header has no standalone runtime path. Callers include it to obtain constants, prototypes, inline helpers, or validation routines that are executed from neighboring tests.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: PowerPC ptrace regsets and the local `utils`/register helper layer.

## Integration Points
Integrates with the PowerPC kselftest ptrace suite, kernel ptrace regset implementations, and child/parent synchronization patterns used to observe live or checkpointed register state.

## Risks
ptrace behavior is sensitive to exact stop state, regset sizes, and PowerPC kernel feature support.

## Test/Build Signals
Build success of including tests is the primary signal; there is no standalone binary for this header.
