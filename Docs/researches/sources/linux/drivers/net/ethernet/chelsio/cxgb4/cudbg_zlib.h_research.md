# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cudbg_zlib.h

## Purpose

This header declares CUDBG zlib compression parameters, the per-chunk compression header, workspace sizing, and the compression function prototype.

## Important APIs/data structures

- `CUDBG_ZLIB_COMPRESS_ID` identifies zlib-compressed chunks in CUDBG output.
- `CUDBG_ZLIB_WIN_BITS` and `CUDBG_ZLIB_MEM_LVL` define zlib deflate settings.
- `struct cudbg_compress_hdr` stores compression ID, decompressed size, compressed size, and reserved space for future metadata.
- `cudbg_get_workspace_size()` returns the zlib deflate workspace size for the configured parameters.
- `cudbg_compress_buff()` is implemented in `cudbg_zlib.c`.

## Control flow

The only executable logic is the inline workspace-size helper, which delegates to `zlib_deflate_workspacesize()`. Orchestration code uses a nonzero size as the signal that zlib support is available.

## Dependencies

This header depends on Linux zlib and CUDBG buffer/init declarations being visible to callers. It is included by `cxgb4_cudbg.c`, `cudbg_lib.c`, and `cudbg_zlib.c`.

## Integration points

`cxgb4_cudbg.c` uses `cudbg_get_workspace_size()` to decide whether to enable compression and size workspace allocation. `cudbg_lib.c` uses compression constants and calls `cudbg_compress_buff()` through the common write path.

## Risks

- Changing zlib parameters changes workspace requirements and may affect dump compatibility/performance.
- The reserved array makes the compression header large; collectors must account for this overhead in output sizing.
- A zero workspace size disables compression, so build or zlib configuration changes can alter dump size behavior.

## Test/build signals

Successful compilation with kernel zlib headers validates the interface. Runtime signals include compression being enabled when workspace sizing succeeds, and dump readers recognizing `CUDBG_ZLIB_COMPRESS_ID` chunks.
