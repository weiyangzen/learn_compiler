# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cudbg_common.c

## Purpose

This file provides shared CUDBG buffer management helpers used by debug entity collectors. It abstracts direct writes into the final ethtool dump buffer versus staging writes through a compression buffer.

## Important APIs/data structures

- `cudbg_get_buff()` reserves or supplies a `struct cudbg_buffer` for a requested entity/chunk size.
- `cudbg_put_buff()` clears compressed staging memory when compression is active and resets the temporary buffer descriptor.
- `cudbg_update_buff()` advances the output buffer offset after an uncompressed write.
- The functions operate on `struct cudbg_init` and `struct cudbg_buffer` from CUDBG headers.

## Control flow

`cudbg_get_buff()` checks that the requested size fits in the output buffer. If compression is active, it verifies the request fits in `compress_buff_size` and points the caller at `pdbg_init->compress_buff` with offset zero. If compression is disabled, it points directly into the output buffer at the current offset.

After a collector finishes, `cudbg_write_and_release_buff()` in `cudbg_lib.c` either calls `cudbg_update_buff()` or compression code, then calls `cudbg_put_buff()`. `cudbg_put_buff()` zeroes the compression buffer only when compression is enabled.

## Dependencies

The file depends on `cxgb4.h`, `cudbg_if.h`, and `cudbg_lib_common.h` for adapter context, CUDBG error constants, compression type values, and buffer structures. It uses normal kernel memory functions.

## Integration points

Almost every collector in `cudbg_lib.c` calls these helpers to reserve output space. `cudbg_zlib.c` relies on the same `struct cudbg_buffer` offset semantics when writing compressed chunks into the destination dump.

## Risks

- The initial output-size check uses `pdbg_buff->offset + size`; integer overflow would be problematic if impossible bounds were not enforced elsewhere.
- With compression enabled, callers must not assume `pin_buff->offset` points into the final output buffer.
- `cudbg_update_buff()` assumes data was already written in place and simply advances by the requested size.

## Test/build signals

Compilation is covered by `cudbg_common.o` in the cxgb4 build. Runtime validation includes entity collection with and without compression, correct `CUDBG_STATUS_NO_MEM` returns for undersized output buffers, and no stale data leakage from compression-buffer reuse.
