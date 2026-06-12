# Research: sources/linux/lib/inflate.c

## Purpose

This file implements gzip/deflate decompression support used by the Linux boot/uncompression environment and related standalone builds. It parses gzip headers, builds Huffman decode tables, inflates stored/fixed/dynamic deflate blocks into a 32 KiB sliding window, and validates CRC and output length.

## Important APIs/Data Structures

- `struct huft` represents Huffman table entries, including extra-bit operation, bit count, literal/base value, or pointer to a subtable.
- Deflate tables include `border[]`, `cplens[]`, `cplext[]`, `cpdist[]`, and `cpdext[]`.
- Global bit-buffer state is `bb` and `bk`; output window position is aliased through `wp` to `outcnt`.
- Core routines are `huft_build()`, `huft_free()`, `inflate_codes()`, `inflate_stored()`, `inflate_fixed()`, `inflate_dynamic()`, `inflate_block()`, and `inflate()`.
- Gzip wrapper and validation are in `makecrc()` and `gunzip()`.
- Allocation is either a small bump allocator using `free_mem_ptr/free_mem_end_ptr` or `kmalloc/kfree` under `NO_INFLATE_MALLOC`.

## Control Flow

`gunzip()` reads magic bytes, method, flags, timestamp, extra fields, original name, and comment, rejecting encryption, multipart input, reserved flags, and non-deflate methods. It then calls `inflate()`. `inflate()` initializes the sliding window and bit buffer, repeatedly calls `inflate_block()` until the last-block bit is set, backs up unused lookahead bytes, and flushes remaining output. `inflate_block()` reads the block type and dispatches stored, fixed-Huffman, or dynamic-Huffman decoding. Stored blocks align to a byte boundary, validate length/complement, and copy raw bytes. Fixed and dynamic blocks build Huffman tables and call `inflate_codes()`, which decodes literals and length/distance pairs, copying from the circular sliding window. After inflate, `gunzip()` reads the trailer CRC and uncompressed length and compares them to computed state.

## Dependencies

- Depends on external decompressor environment symbols and helpers supplied by the included gzip/unzip context, such as `get_byte()`, `flush_window()`, `window`, `outcnt`, `bytes_out`, `inptr`, `error()`, `memzero()`, `WSIZE`, and typedefs like `uch`, `ush`, and `ulg`.
- Includes `<linux/compiler.h>` and optionally `<linux/slab.h>`.
- Optional build macros alter behavior: `STATIC`, `INIT`, `NO_INFLATE_MALLOC`, `PKZIP_BUG_WORKAROUND`, `ARCH_HAS_DECOMP_WDOG`, `NOMEMCPY`, `DEBUG`, and `RCSID`.

## Integration Points

- The file is designed to be included or compiled in decompressor contexts where gzip support code provides I/O, output window storage, memory bounds, and error reporting.
- `flush_window()` integration is central: output is buffered in the sliding window and flushed whenever it fills or inflate completes.
- `arch_decomp_wdog()` integration allows architectures to service a watchdog during long decompression.

## Risks

- The code uses many globals and macros from its embedding environment, so integration mistakes surface as build failures or decompressor corruption.
- Huffman table construction and bit-buffer macros use goto-based underrun handling; all paths must preserve allocation cleanup.
- Several malformed input cases return generic compressed-format errors, making diagnosis coarse.
- The internal bump allocator resets only when its allocation count returns to zero; leaks along unusual error paths could exhaust the boot-time free region.
- Dynamic Huffman parsing has strict length/count bounds, but the implementation is old and sensitive to macro configuration.

## Test/Build Signals

- Build signals depend heavily on the embedding decompressor context and macro definitions.
- Runtime signals are gzip header validation errors, inflate error codes 1-4, CRC mismatch, length mismatch, successful output flush, and watchdog calls when enabled.
- Useful tests include stored, fixed, and dynamic deflate blocks; optional gzip fields; truncated input; bad CRC/length; invalid block type; and memory-exhaustion paths.
