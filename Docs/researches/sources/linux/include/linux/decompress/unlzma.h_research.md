# Research: sources/linux/include/linux/decompress/unlzma.h

## Purpose
`unlzma.h` declares the LZMA decompressor entry point used by kernel decompression code.

## Important APIs/data structures
The public API is `unlzma()` using the standard decompressor signature: input buffer and length, fill and flush callbacks, output buffer, input-position pointer, and error callback.

## Control flow
The caller selects `unlzma()` for LZMA input, then provides either all input up front or a refill callback. Output is delivered to a caller buffer or through a flush callback depending on call mode.

## Dependencies
The header is minimal and does not include other kernel headers.

## Integration points
It integrates with `decompress/generic.h` by matching `decompress_fn`, and with boot/ramdisk decompressor memory conventions.

## Risks
The prototype does not encode buffer sizes beyond `len`, so caller and implementation must agree on the common decompressor contract. Error callback text is not structured.

## Test/build signals
Build signal is LZMA decompressor users compiling against `unlzma()`. Runtime signals include correct decompression for known LZMA payloads, failure behavior on malformed input, and streaming callback coverage.
