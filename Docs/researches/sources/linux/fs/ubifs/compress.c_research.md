# Research: sources/linux/fs/ubifs/compress.c

## Purpose

`compress.c` centralizes UBIFS compression and decompression. It hides the Linux asynchronous compression API behind UBIFS-oriented helpers that accept raw buffers or folios, fall back to uncompressed storage when compression is unsuitable or fails, and initialize the compressor registry used by data-node read/write paths.

## Important APIs/Data Structures

- `struct ubifs_compressor *ubifs_compressors[UBIFS_COMPR_TYPES_CNT]`: global compressor registry indexed by UBIFS compression type.
- Static compressor descriptors: `none_compr`, `lzo_compr`, `zlib_compr`, and `zstd_compr`. Build options decide whether each real compressor has a Crypto API name.
- `union ubifs_in_ptr`: internal helper that lets shared compression code consume either a memory buffer or a `struct folio`.
- Public APIs:
  - `ubifs_compress()` and `ubifs_compress_folio()`.
  - `ubifs_decompress()` and `ubifs_decompress_folio()`.
  - `ubifs_compressors_init()` and `ubifs_compressors_exit()`.
- Internal helpers:
  - `ubifs_compress_common()`.
  - `ubifs_decompress_common()`.
  - `compr_init()` and `compr_exit()`.

## Control Flow

Compression starts from `ubifs_compress()` for buffers or `ubifs_compress_folio()` for folios. Both pass an input pointer union to `ubifs_compress_common()`. The common helper skips real compression when the caller requested `UBIFS_COMPR_NONE` or the input is below `UBIFS_MIN_COMPR_LEN`. For real compressors it caps the destination length to require at least `UBIFS_MIN_COMPRESS_DIFF` bytes of benefit, submits an `acomp` request, retries through a cloned request if the Crypto API returns `-EAGAIN`, and records the resulting compressed length. On any error or non-beneficial case it copies the original input to the output, sets `*out_len` to the original length, and changes `*compr_type` to `UBIFS_COMPR_NONE`.

Decompression starts from `ubifs_decompress()` or `ubifs_decompress_folio()`, which call `ubifs_decompress_common()`. The helper validates the compression type, checks whether the selected compressor was compiled in, copies directly for `UBIFS_COMPR_NONE`, or submits a Crypto API decompress request. It reports decompression errors with compressor name and input size.

Initialization calls `compr_init()` for LZO, ZSTD, and ZLIB in that order, then installs the `none` compressor. Partial initialization failures unwind the compressors initialized so far. Exit frees the real compressor handles.

## Dependencies

- Includes `crypto/acompress.h` and uses `crypto_alloc_acomp()`, `crypto_free_acomp()`, `crypto_acomp_compress()`, `crypto_acomp_decompress()`, request setters, `crypto_wait_req()`, and `crypto_req_done()`.
- Uses folio helpers `memcpy_from_folio()` and `memcpy_to_folio()`.
- Uses UBIFS constants and types from `ubifs.h`, including compression enum values, block thresholds, and `struct ubifs_info`.
- Uses kernel allocation flags `GFP_NOFS` and `__GFP_NOWARN` for request cloning.

## Integration Points

- `file.c` reads data nodes through `ubifs_decompress_folio()` and writes compressed nodes through journal code that calls the compression helpers.
- `crypto.c` depends on the compressed size field for encrypted data nodes, so compression happens logically before encryption and decompression after decryption.
- Mount/module initialization must call `ubifs_compressors_init()` before any data-node I/O can select real compression.
- Build configuration gates LZO, ZLIB, and ZSTD availability. A compressor descriptor may exist without a `capi_name`, and decompression of that type then fails.

## Risks

- Bad or corrupted on-flash compression type returns `-EINVAL`; callers must treat this as filesystem data corruption.
- If a filesystem contains data compressed with an algorithm not compiled into the kernel, decompression fails even though the descriptor name is known.
- Compression silently falls back to uncompressed output on compression errors. That is safe for writes but can hide compressor failures unless callers or tests inspect the returned compression type.
- Folio offset and length correctness is delegated to callers; invalid ranges would corrupt copies or Crypto API request setup.
- `*out_len` must describe a valid output capacity on entry. The helper writes the final length back, but it assumes the supplied output buffer can hold the uncompressed input for fallback.

## Test/Build Signals

- Build coverage should include `CONFIG_UBIFS_FS_LZO`, `CONFIG_UBIFS_FS_ZLIB`, and `CONFIG_UBIFS_FS_ZSTD` combinations, especially missing-compressor decompression paths.
- Runtime signals include successful reads/writes of compressed and uncompressed UBIFS files, with data sizes below and above `UBIFS_MIN_COMPR_LEN`.
- Error-path tests should cover `-EAGAIN` async compression/decompression request handling and fallback-to-none compression behavior.
- Encrypted-file tests should combine compression with `crypto.c` paths because the data-node payload length changes after padding/encryption.
