# Research: sources/linux/include/linux/decompress/unlzo.h

## Purpose
`unlzo.h` declares the LZO decompressor entry point for kernel decompression users.

## Important APIs/data structures
The only API is `unlzo()` with input buffer/length, fill callback, flush callback, output buffer, input-position pointer, and error callback.

## Control flow
Generic decompression code invokes `unlzo()` after identifying an LZO stream. Input and output can be buffer-backed or callback-backed following the shared decompressor convention.

## Dependencies
The header has no explicit dependencies, keeping it suitable for early decompression code.

## Integration points
`unlzo()` is one algorithm implementation behind the generic decompressor dispatch interface.

## Risks
Caller-provided callbacks and buffers must be consistent with the selected mode. Early-boot users need to ensure the implementation's allocations fit the decompressor memory model.

## Test/build signals
Build signal is LZO decompressor compilation. Runtime signals include known-good LZO payload decompression, malformed input rejection, and correct callback sequencing.
