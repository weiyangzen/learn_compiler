# Research: sources/linux/drivers/block/zram/backend_lz4.c

## Purpose
This file implements zram's LZ4 backend, supporting both plain LZ4 compression and dictionary-assisted operation through the shared `zcomp_ops` interface.

## Important APIs/Data Structures
- `struct lz4_ctx`: per-stream state holding either a raw compression scratch buffer or `LZ4_stream_t`/`LZ4_streamDecode_t` objects for dictionary mode.
- `lz4_setup_params()` sets a default acceleration level and optionally preloads a dictionary into `params->drv_data`.
- `lz4_compress()` chooses between `LZ4_compress_fast()` and `LZ4_compress_fast_continue()`.
- `lz4_decompress()` chooses between `LZ4_decompress_safe()` and `LZ4_decompress_safe_continue()`.
- `backend_lz4`: backend named `"lz4"`.

## Control Flow
- Shared parameter setup optionally allocates a reusable dictionary stream and loads `params->dict` into it.
- `lz4_create()` allocates either a raw `LZ4_MEM_COMPRESS` workspace for non-dictionary mode or dedicated encode/decode stream objects when a dictionary is present.
- Compression resets dictionary state by copying the preloaded stream from `params->drv_data` before `*_continue()` calls.
- Decompression resets decode state with `LZ4_setStreamDecode()` before dictionary-based decode.
- `lz4_destroy()` frees whichever variant of per-stream resources was allocated.

## Dependencies
- LZ4 kernel API from `<linux/lz4.h>`.
- Generic parameter/context types from `zcomp.h`.

## Integration Points
- Registered by `zcomp.c` when `CONFIG_ZRAM_BACKEND_LZ4` is enabled.
- Uses `params->dict`, `params->dict_sz`, and `params->level` supplied by the generic zram compression layer.

## Risks
- Dictionary and non-dictionary modes allocate different state shapes, so setup and teardown must stay paired.
- The dictionary preload path treats short `LZ4_loadDict()` results as invalid and rejects setup.
- Compression failures collapse to `-EINVAL`, so diagnostics are intentionally minimal.

## Test/Build Signals
- Build signals are successful linkage against LZ4 compress/decompress helpers.
- Runtime signals include successful creation in both dictionary and non-dictionary modes and valid nonzero compressed lengths returned through `req->dst_len`.
