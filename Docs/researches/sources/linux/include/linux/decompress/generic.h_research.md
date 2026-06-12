# Research: sources/linux/include/linux/decompress/generic.h

## Purpose
`generic.h` defines the common decompressor function type and the method-detection helper used by kernel decompression callers.

## Important APIs/data structures
`decompress_fn` is a function pointer type shared by gzip, bzip2, lz4, lzma, lzo, xz, and zstd style decompressors. It accepts input buffer/length, fill and flush callbacks, output buffer, input-position pointer, and error callback. `decompress_method()` inspects an input buffer and returns the matching decompressor function plus an optional method name.

## Control flow
A caller samples compressed input bytes, calls `decompress_method()`, then invokes the returned function using either complete-buffer or callback-streaming conventions described in the comment.

## Dependencies
The header is standalone and deliberately avoids heavy dependencies because it is used in early decompression contexts.

## Integration points
It is the dispatch contract that lets generic unpacking code avoid knowing each compression algorithm's concrete symbol. Individual algorithm headers expose functions that match `decompress_fn`.

## Risks
The comment documents strict mode rules: nonzero `len` implies all input is already present and `fill` should be NULL; zero `len` may require allocation or a suitably sized `inbuf`. Violating these assumptions can cause decompressor-specific failures. Method detection depends on enough header bytes being available.

## Test/build signals
Build signal is all decompressor functions matching `decompress_fn`. Runtime signals include detecting each supported magic/header, returning the expected method name, and successfully invoking the returned function with callback and non-callback modes.
