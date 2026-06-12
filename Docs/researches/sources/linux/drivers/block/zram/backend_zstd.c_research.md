# Research: sources/linux/drivers/block/zram/backend_zstd.c

## Purpose
This file integrates Zstandard into zram's backend interface, including support for custom-memory-backed dictionary objects and per-stream contexts for both dictionary and non-dictionary modes.

## Important APIs/Data Structures
- `struct zstd_ctx`: per-stream encode/decode context pointers plus optional embedded workspace buffers.
- `struct zstd_params`: shared per-compressor state stored in `params->drv_data`, holding custom allocators, optional `cdict`/`ddict`, and cached compression parameters.
- `zstd_setup_params()` picks a default level, computes parameters, and creates by-reference dictionary objects.
- `backend_zstd`: exported backend named `"zstd"`.

## Control Flow
- `zstd_setup_params()` allocates `zstd_params`, installs custom allocation callbacks, computes `zstd_get_params()`/`zstd_get_cparams()`, and prepares shared `cdict`/`ddict` objects.
- `zstd_create()` allocates `zstd_ctx`. Without a dictionary it allocates explicit workspaces and embeds `cctx`/`dctx` into them; with a dictionary it allocates advanced contexts using the stored custom allocator.
- `zstd_compress()` chooses between `zstd_compress_cctx()` and `zstd_compress_using_cdict()`, storing the compressed size in `req->dst_len`.
- `zstd_decompress()` similarly chooses plain or dictionary-backed decode.
- `zstd_destroy()` frees either workspace-backed embedded contexts or allocator-backed dynamic contexts, while `zstd_release_params()` frees shared dictionaries and parameter storage.

## Dependencies
- Kernel Zstandard API from `<linux/zstd.h>`.
- Generic zram parameter/context types from `zcomp.h`.

## Integration Points
- Included by `zcomp.c` under `CONFIG_ZRAM_BACKEND_ZSTD`.
- Uses `params->dict`, `params->dict_sz`, and `params->level` from the generic layer, while storing extra backend-private state in `params->drv_data`.

## Risks
- The file has the richest parameter lifecycle among the backends; errors during setup or context creation can leak or double-free if teardown ordering changes.
- Dictionary mode and non-dictionary mode use different allocation models, so destroy paths depend on correct branch pairing.
- All library errors collapse to `-EINVAL`, reducing diagnostic precision.

## Test/Build Signals
- Build signals are successful linkage against Zstd context, dictionary, and parameter APIs.
- Runtime signals include valid default-level initialization, successful dictionary object creation when configured, and round-trip compression/decompression without `zstd_is_error()` failures.
