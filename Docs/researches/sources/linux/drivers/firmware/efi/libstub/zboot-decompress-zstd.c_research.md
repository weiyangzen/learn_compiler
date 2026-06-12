# Research: sources/linux/drivers/firmware/efi/libstub/zboot-decompress-zstd.c

## Purpose

This file implements zstd decompression for EFI zboot images. It allocates a zstd workspace, decompresses the embedded payload into the selected image buffer, and synchronizes the decompressed executable image.

## Important APIs/Data Structures

- Extern symbols `_gzdata_start`, `_gzdata_end`, and `payload_size` describe the compressed payload despite the generic `_gzdata` name.
- Static `wksp_size` and `wksp` hold zstd decompressor workspace state.
- `efi_zboot_decompress_init()` queries `zstd_dctx_workspace_bound()`, allocates workspace, and returns payload size.
- `efi_zboot_decompress()` initializes a dctx, decompresses the payload excluding the trailing size field, frees workspace, checks `zstd_get_error_code()`, and syncs cache.

## Control Flow

Initialization prepares workspace before zboot allocates the output image. Decompression runs once into the provided buffer, frees workspace immediately afterward, and reports `EFI_LOAD_ERROR` on zstd errors.

## Dependencies

It depends on Linux zstd helpers, `decompress_sources.h`, EFI allocation/free helpers, embedded payload linker symbols, and `efi_cache_sync_image()`.

## Integration Points

`zboot.c` uses this implementation behind the compression-agnostic zboot decompression API. The output is the kernel image passed to the common EFI stub path.

## Risks

The input length subtracts four bytes for the stored uncompressed size, so linker/layout changes must preserve that format. Workspace allocation failure prevents boot. The decompressor trusts the caller's `outlen` from `payload_size`; mismatch causes decompression failure.

## Test/Build Signals

Build signals include zstd zboot configurations. Runtime tests should boot a zstd-compressed EFI zboot image and verify clean failure on corrupted or truncated compressed data.
