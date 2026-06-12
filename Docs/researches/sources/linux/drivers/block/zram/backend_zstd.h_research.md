# Research: sources/linux/drivers/block/zram/backend_zstd.h

## Purpose
This header exports the Zstandard backend symbol to zram's compression dispatcher.

## Important APIs/Data Structures
- Includes `zcomp.h`.
- Declares `extern const struct zcomp_ops backend_zstd;`.

## Control Flow
There is no runtime flow in the header. It is a compile-time declaration point only.

## Dependencies
- Depends on `zcomp.h` for the shared backend interface type.

## Integration Points
- Included by `zcomp.c` so `"zstd"` can be entered into the backend registry when configured.

## Risks
- Declaration/definition mismatches surface as build failures.

## Test/Build Signals
- Successful symbol resolution of `backend_zstd` is the primary build signal.
- Runtime evidence is indirect through compressor availability and lookup.
