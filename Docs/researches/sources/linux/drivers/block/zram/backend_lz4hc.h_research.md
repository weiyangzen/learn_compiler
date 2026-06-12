# Research: sources/linux/drivers/block/zram/backend_lz4hc.h

## Purpose
This header declares the exported LZ4HC backend object for the zram compression dispatcher.

## Important APIs/Data Structures
- Includes `zcomp.h`.
- Declares `extern const struct zcomp_ops backend_lz4hc;`.

## Control Flow
There is no runtime logic. The header is compile-time glue between the backend implementation and the dispatcher.

## Dependencies
- Depends on `zcomp.h` for the shared backend interface.

## Integration Points
- Included by `zcomp.c` so the `"lz4hc"` backend can be added to the backend table when configured.

## Risks
- Header/implementation mismatch would break the build rather than degrade runtime behavior.

## Test/Build Signals
- Successful linkage of `backend_lz4hc` is the relevant build signal.
- Runtime visibility is indirect through backend lookup and available-compressor reporting.
