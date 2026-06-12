# Research: sources/linux/fs/ntfs3/lib/lib.h

## Purpose
This header is the small public interface for the NTFS3 system-compression decompression library. It declares allocator, free, and decompression entry points for XPRESS and LZX decompressors used by NTFS3 compressed file support.

## Important APIs and Data Structures
The header forward-declares `struct xpress_decompressor` and `struct lzx_decompressor` through function signatures. XPRESS APIs are `xpress_allocate_decompressor()`, `xpress_free_decompressor()`, and `xpress_decompress()`. LZX APIs are `lzx_allocate_decompressor()`, `lzx_free_decompressor()`, and `lzx_decompress()`. Both decompression functions take compressed input buffer/size and caller-provided uncompressed output buffer/size.

## Control Flow
Callers allocate a reusable decompressor object, call the format-specific decompression function for one compressed payload, then free the object when finished. The object owns scratch tables and work arrays, while compressed and uncompressed buffers remain caller-owned.

## Dependencies
The header only includes Linux types and relies on implementations in `xpress_decompress.c` and `lzx_decompress.c`. It is adapted for kernel use and intentionally hides decompressor struct layouts from callers.

## Integration Points
NTFS3 compressed-data paths include this header to invoke LZX or XPRESS decompression for Windows system-compressed streams. The implementation files include it to keep exported prototypes consistent with definitions.

## Risks
The API exposes raw pointers and sizes, so callers must choose the correct decompressor for the stream format and provide the exact expected uncompressed size. The decompressor objects are reusable scratch state but not documented as internally synchronized, so callers should not share one object concurrently.

## Test and Build Signals
Build signals are prototype/definition agreement for both decompressor implementations. Runtime signals include allocation failure handling, decompression success for known XPRESS and LZX samples, invalid stream rejection, and correct cleanup through the free functions, including NULL-safe free behavior in the implementations.
