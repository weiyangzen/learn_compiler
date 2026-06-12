# Research: sources/linux/lib/lzo/lzo1x_compress.c

## Purpose

This file implements the LZO1X-1 compressor used by the kernel. It is written so the same body can compile into the normal compressor or, when included by `lzo1x_compress_safe.c`, into bounded-output safe variants.

## Important APIs and Data Structures

- Exported APIs in the normal build: `lzo1x_1_compress` and `lzorle1x_1_compress`, transformed through the `LZO_SAFE()` macro.
- Internal compressor: `lzo1x_1_do_compress()` scans a chunk, maintains the dictionary, emits literal runs, match instructions, and optional zero-run instructions.
- Generic wrapper: `lzogeneric1x_1_compress()` handles bitstream version bytes, chunking, dictionary clearing, final literals, and the end marker.
- Work memory: `wrkmem` is interpreted as a `lzo_dict_t` array sized by `D_SIZE`; a build assertion checks it fits in `LZO1X_1_MEM_COMPRESS`.
- State fields: `state_offset` records where trailing literal-count bits should be patched into the previous instruction, and `tp` carries pending literal count across chunks.

## Control Flow

`lzo1x_1_compress()` calls the generic wrapper with bitstream version zero. `lzorle1x_1_compress()` passes `LZO_VERSION`, causing a two-byte stream version prefix and enabling run-length encoding of zero runs. The wrapper processes input in chunks capped by the maximum M4 offset, clears the hash dictionary per chunk, and invokes `lzo1x_1_do_compress()`.

Inside `lzo1x_1_do_compress()`, the loop skips forward through literals, reads a 32-bit value, and either detects an RLE zero run or hashes the value into the dictionary. On a dictionary hit, it emits pending literals, counts the match length using architecture-specific word comparisons or byte comparisons, chooses an M2, M3, or M4 instruction by distance and length, and updates state for following inline literals. At the end, the wrapper emits any final literal run and writes the LZO end marker.

## Dependencies

The file depends on `<linux/module.h>`, `<linux/kernel.h>`, `<linux/unaligned.h>`, `<linux/lzo.h>`, and `lzodefs.h`. It uses `COPY4`, `COPY8`, match length constants, distance limits, marker constants, zero-run constants, `lzo_dict_t`, and dictionary hash sizing from `lzodefs.h`. It uses LZO error codes and work-memory sizing from `<linux/lzo.h>`.

## Integration Points

The normal compressor object exports GPL symbols for classic LZO and LZO-RLE compression. `lzo1x_compress_safe.c` includes this file with `LZO_SAFE(name)` and `HAVE_OP()` redefined, producing safe symbol variants from the same implementation. The generated bitstreams are consumed by `lzo1x_decompress_safe.c`, including the versioned RLE encoding when the first byte is `17`.

## Risks

The normal build defines `HAVE_OP(x)` as always true, so output capacity enforcement depends on callers providing a large enough buffer. The compressor uses fast unaligned loads, dictionary indexes stored in `unsigned short`, and manual instruction encoding; mistakes can produce ambiguous streams or overruns. The RLE path includes a specific adjustment for certain M4 distance/length combinations to avoid ambiguity with zero-run encoding. Chunk boundary handling and final literal patching through `state_offset` are sensitive to off-by-one errors.

## Test and Build Signals

Build signals are exported `lzo1x_1_compress` and `lzorle1x_1_compress` symbols and the compressor module description when not compiled through the safe include path. Runtime tests should include round trips through `lzo1x_decompress_safe`, all-zero buffers to exercise RLE, incompressible data, short inputs under 20 bytes, long inputs split into multiple chunks, maximum-offset matches, and both regular and RLE bitstream versions.
