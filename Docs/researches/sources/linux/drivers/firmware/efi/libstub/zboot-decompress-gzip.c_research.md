# Research: sources/linux/drivers/firmware/efi/libstub/zboot-decompress-gzip.c

## Purpose

This file implements gzip decompression for EFI zboot images. It initializes zlib inflate state over the embedded compressed payload, reports the uncompressed payload size, inflates into the caller's allocation, and synchronizes executable cache state.

## Important APIs/Data Structures

- Extern symbols `_gzdata_start`, `_gzdata_end`, and `payload_size` describe the embedded compressed data.
- Static `struct z_stream_s stream` stores inflate state.
- `efi_zboot_decompress_init()` skips the gzip header, allocates zlib workspace pages, initializes raw deflate mode, and returns `payload_size`.
- `efi_zboot_decompress()` inflates into the output buffer, ends zlib state, frees workspace, and calls `efi_cache_sync_image()`.

## Control Flow

The zboot entry first calls init to learn allocation size and prepare workspace. Decompression then sets output pointers, runs `zlib_inflate()`, frees workspace regardless of success, checks for `Z_STREAM_END`, and returns EFI load status.

## Dependencies

It depends on zlib inflate sources included directly, EFI page allocation/free helpers, embedded payload linker symbols, and architecture cache-sync hook.

## Integration Points

`zboot.c` calls this through the generic `efi_zboot_decompress_init()` / `efi_zboot_decompress()` interface selected by compression type. The decompressed image is then passed into `efi_stub_common()`.

## Risks

The code assumes a simple 10-byte gzip header with no recorded filename or extra fields. Corrupt payloads or mismatched `payload_size` cause load failure or truncated output. Workspace allocation must be freed exactly once.

## Test/Build Signals

Build signals include gzip zboot configurations linking zlib inflate objects. Runtime validation includes booting a gzip zboot image, detecting corrupted payloads, and verifying instruction-cache synchronization on architectures that need it.
