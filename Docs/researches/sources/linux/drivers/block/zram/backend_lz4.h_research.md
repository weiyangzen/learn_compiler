# Research: sources/linux/drivers/block/zram/backend_lz4.h

## Purpose
This header publishes the LZ4 backend definition for inclusion in the zram backend registry.

## Important APIs/Data Structures
- Includes `zcomp.h`.
- Declares `extern const struct zcomp_ops backend_lz4;`.

## Control Flow
The header has no runtime behavior; it is a declaration surface for the backend symbol.

## Dependencies
- Depends on `zcomp.h` for the `zcomp_ops` type.

## Integration Points
- Used by `zcomp.c` to register the `"lz4"` backend when enabled.

## Risks
- Any mismatch with `backend_lz4.c` would be caught during compilation or linking.

## Test/Build Signals
- Successful module linkage is the main signal.
- Indirect runtime signal is that `"lz4"` appears in the available-compressor list only when this symbol is linked in.
