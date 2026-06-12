# Research: sources/linux/include/linux/decompress/inflate.h

## Purpose
`inflate.h` declares the gzip/inflate decompressor entry point used by kernel decompression paths.

## Important APIs/data structures
The public API is `gunzip()` with the common decompressor parameters: input buffer and length, `fill` callback, `flush` callback, output buffer, input position pointer, and error callback.

## Control flow
Callers pass either a preloaded gzip stream or provide a streaming `fill()` function. The decompressor writes to the provided output buffer or flushes chunks through the callback.

## Dependencies
This header is intentionally minimal and does not include other headers, supporting early boot and standalone decompressor builds.

## Integration points
`gunzip()` matches the `decompress_fn` typedef in `generic.h`, allowing generic code to dispatch gzip streams through the same call path as other compression formats.

## Risks
The caller must provide valid buffers/callbacks consistent with the common decompressor contract. The error channel is callback-only, so callers need to propagate decompression failure from the integer return value and callback side effects.

## Test/build signals
Build signal is gzip decompressor users compiling against `gunzip()`. Runtime signals include successful decompression of valid gzip streams, failure on corrupt streams, and correct input-position reporting.
