# Research: sources/linux/include/linux/lzo.h

## Purpose
Declares the kernel subset of the LZO real-time compression interface, including standard LZO1X, RLE-flavored compression, safe compression variants, and safe decompression.

## Important APIs/Data Structures
Constants include `LZO1X_1_MEM_COMPRESS`, `LZO1X_MEM_COMPRESS`, `lzo1x_worst_compress(x)`, and error codes `LZO_E_*`. APIs include `lzo1x_1_compress`, `lzo1x_1_compress_safe`, `lzorle1x_1_compress`, `lzorle1x_1_compress_safe`, and `lzo1x_decompress_safe`.

## Control Flow
Callers allocate work memory of `LZO1X_1_MEM_COMPRESS`, choose standard or RLE compression, provide destination length pointers updated by the implementation, and use safe decompression with overrun checks.

## Dependencies
The header relies on kernel-visible `size_t` from includers or common compilation context; it includes no local headers.

## Integration Points
Used by kernel components needing fast compression with explicit workspace management and bounded output.

## Risks
Unsafe compression variants can overrun if destination sizing is wrong; safe variants should be preferred when the destination limit matters. Return codes are negative errors except `LZO_E_OK`.

## Test/Build Signals
Tests should cover worst-case sizing, safe compression destination limits, malformed compressed input, RLE/non-RLE round trips, and all documented error returns.
