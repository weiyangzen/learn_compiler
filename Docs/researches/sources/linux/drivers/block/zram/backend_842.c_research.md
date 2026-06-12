# Research: sources/linux/drivers/block/zram/backend_842.c

## Purpose
This file implements the zram compression backend wrapper for the 842 algorithm, exposing it through the generic `zcomp_ops` interface.

## Important APIs/Data Structures
- `create_842()` allocates `SW842_MEM_COMPRESS` bytes into `zcomp_ctx.context`.
- `compress_842()` and `decompress_842()` translate `zcomp_req` calls into `sw842_compress()` and `sw842_decompress()`.
- `backend_842`: exported `struct zcomp_ops` with name `"842"`.

## Control Flow
- `setup_params_842()` and `release_params_842()` are no-ops because this backend has no shared parameter preprocessing in this file.
- Per-stream setup calls `create_842()`, which allocates compression scratch memory.
- Compression updates `req->dst_len` only on success.
- Decompression uses the caller-provided destination length and returns the raw 842 decompressor status.
- Stream teardown frees the scratch buffer in `destroy_842()`.

## Dependencies
- Linux 842 software-compression API from `<linux/sw842.h>`.
- Generic zram compressor abstractions from `zcomp.h`.

## Integration Points
- Included in the backend table in `zcomp.c` when `CONFIG_ZRAM_BACKEND_842` is enabled.
- Exposes the runtime-visible compressor name `"842"` used by zram compressor selection.

## Risks
- Parameter setup is intentionally empty, so any future algorithm tuning would require extending this file.
- Compression allocates only a compression workspace; decompression depends entirely on the library needing no persistent per-stream scratch here.

## Test/Build Signals
- Build success depends on `CONFIG_ZRAM_BACKEND_842` pulling in the 842 library symbols.
- Runtime signals are successful `zcomp_create("842", ...)`, correct compression/decompression return codes, and absence of `-ENOMEM` during stream creation.
