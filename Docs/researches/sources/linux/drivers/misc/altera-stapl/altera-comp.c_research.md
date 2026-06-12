# Research: sources/linux/drivers/misc/altera-stapl/altera-comp.c

## Purpose
Provides the decompressor used by the Altera Jam/STAPL bytecode interpreter for compressed Boolean array data.

## Important APIs/Data Structures
The exported local API is `altera_shrink()`. Helpers `altera_bits_req()` and `altera_read_packed()` compute bit widths and read variable-width packed fields from the compressed stream. Constants define 16-bit width, 8-bit bytes, 3-byte literal blobs, and an 8192-byte match window.

## Control Flow
`altera_shrink()` clears the output buffer, reads the uncompressed length from the input stream, rejects oversized output, then loops until `data_length` bytes are produced. A flag bit of 0 copies up to three literal bytes; a flag bit of 1 reads an offset and length and copies prior output bytes, LZ-style. Versioned files reduce the match window by one.

## Dependencies
Depends on `linux/kernel.h` and the prototype in `altera-exprt.h`. It is called from `altera.c` while initializing compressed variables.

## Integration Points
The interpreter passes firmware data slices, compressed size, destination buffer, expected uncompressed size, and Jam version to `altera_shrink()`. A returned length mismatch causes bytecode execution setup to fail.

## Risks
The decompressor trusts bitstream structure beyond the output-length guard; malformed offsets can reference before the output cursor if firmware data is corrupt. It also uses packed bit arithmetic that is sensitive to off-by-one changes.

## Test/Build Signals
Build signal is successful linkage into `altera-stapl.o`. Runtime validation should include compressed and uncompressed Jam arrays and should assert that bad compressed data returns 0 or mismatched length so the interpreter reports `-EIO`.
