# Research: sources/linux/drivers/block/zram/backend_lz4hc.c

## Purpose
This file implements the high-compression LZ4HC backend for zram, reusing the generic `zcomp_ops` abstraction while defaulting to the LZ4HC compression level model.

## Important APIs/Data Structures
- `struct lz4hc_ctx`: per-stream state with either `LZ4HC_MEM_COMPRESS` scratch memory or dictionary-based HC encode/decode streams.
- `lz4hc_setup_params()` sets a default compression level of `LZ4HC_DEFAULT_CLEVEL`.
- `lz4hc_compress()` chooses between plain `LZ4_compress_HC()` and dictionary-driven `LZ4_compress_HC_continue()`.
- `lz4hc_decompress()` uses normal LZ4 decode APIs because the compressed format is still LZ4-compatible.
- `backend_lz4hc`: backend named `"lz4hc"`.

## Control Flow
- Context creation allocates mode-dependent resources similar to `backend_lz4.c`: raw scratch memory when no dictionary is supplied, dedicated stream objects otherwise.
- Dictionary-based compression explicitly resets the HC stream with `LZ4_resetStreamHC()`, loads the dictionary with `LZ4_loadDictHC()`, and then performs continued compression.
- Decompression resets decode state with `LZ4_setStreamDecode()` in dictionary mode.
- Teardown frees stream objects, scratch memory, and the wrapper context.

## Dependencies
- LZ4 kernel API with HC entry points from `<linux/lz4.h>`.
- Shared parameter structures from `zcomp.h`.

## Integration Points
- Conditionally linked and registered by `zcomp.c` under `CONFIG_ZRAM_BACKEND_LZ4HC`.
- Consumes generic dictionary and level fields from `struct zcomp_params`.

## Risks
- Unlike plain LZ4, HC dictionary state is rebuilt per compression call, so dictionary correctness and level propagation are tightly coupled.
- The file returns `-EINVAL` for all compression/decompression failures, which keeps the generic layer simple but loses detailed error differentiation.

## Test/Build Signals
- Build signals are presence of `LZ4HC_*` symbols and successful backend registration.
- Runtime signals are successful context allocation and valid round-trip behavior for both default-level and dictionary-backed configurations.
