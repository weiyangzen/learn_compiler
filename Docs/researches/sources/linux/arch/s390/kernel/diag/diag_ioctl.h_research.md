# Research: sources/linux/arch/s390/kernel/diag/diag_ioctl.h

## Purpose
This header is the internal cross-file declaration point for the diagnose ioctl helper functions implemented in the `diag/` subdirectory.

## Important APIs/data structures
It declares `diag324_pibbuf()`, `diag324_piblen()`, `diag310_memtop_stride()`, `diag310_memtop_len()`, and `diag310_memtop_buf()`.

## Control flow
There is no executable logic. `diag_misc.c` includes this header so it can dispatch `/dev/diag` ioctls to the DIAG310 and DIAG324 helper implementations.

## Dependencies
It depends on `<linux/types.h>` for the declared argument type signatures.

## Integration points
This file ties together `diag_misc.c`, `diag310.c`, and `diag324.c` without exposing those helpers as public UAPI.

## Risks
Because it is a thin declaration header, the main risk is signature drift between declarations and implementations if one side changes without the other.

## Test/build signals
Successful compilation of the `diag/` objects is the immediate signal that the declarations and implementations still match.
