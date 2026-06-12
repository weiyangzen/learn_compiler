# Research: sources/linux/drivers/block/zram/backend_lzo.h

## Purpose
This header exposes the plain LZO backend symbol to zram's compression dispatcher.

## Important APIs/Data Structures
- Includes `zcomp.h`.
- Declares `extern const struct zcomp_ops backend_lzo;`.

## Control Flow
There is no runtime control flow. The header exists only for declaration sharing.

## Dependencies
- Relies on `zcomp.h` for the shared backend type.

## Integration Points
- Included by `zcomp.c`, which may register `"lzo"` in the backend table.

## Risks
- Any declaration mismatch is a build-time problem.

## Test/Build Signals
- The signal is successful compilation and linkage of `backend_lzo`.
- Indirect runtime confirmation comes from backend-name reporting and successful lookup.
