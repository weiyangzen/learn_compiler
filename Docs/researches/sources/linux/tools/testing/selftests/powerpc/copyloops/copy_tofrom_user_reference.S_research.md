# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/copy_tofrom_user_reference.S

## Purpose
Provides a simple reference copy-to/from-user routine with an exception table for validating fault behavior of optimized copy loops.

## Important APIs/Data Structures
Exports `copy_tofrom_user_reference` via `_GLOBAL` and emits a `__ex_table` entry mapping faulting load/store instruction to the fixup path.

## Control Flow
The routine copies byte-by-byte until length is exhausted or a fault transfers control to the fixup, returning the remaining byte count.

## Dependencies
Depends on `asm/ppc_asm.h` for `_GLOBAL` and assembly conventions.

## Integration Points
Linked into exception tests with `exc_validate.c` as the baseline behavior for `copyuser_64_exc_*` targets.

## Risks
The reference must match kernel copy-user return semantics; otherwise exception validators can accuse optimized routines incorrectly.

## Test/Build Signals
Build signal is successful assembly/link of exception targets. Runtime signal is agreement between reference and tested copy loop.
