# Research: sources/linux/include/linux/decompress/bunzip2.h

## Purpose
`bunzip2.h` declares the bzip2 decompressor entry point used by kernel image, initramfs, or ramdisk decompression code.

## Important APIs/data structures
The only API is `bunzip2(unsigned char *inbuf, long len, long (*fill)(void *, unsigned long), long (*flush)(void *, unsigned long), unsigned char *output, long *pos, void (*error)(char *x))`. It follows the common decompressor signature: optional preloaded input, streaming fill callback, streaming flush callback, output buffer, input position output, and error reporter.

## Control flow
The caller either supplies a complete input buffer with nonzero `len` or uses `fill()` to stream input. Output is either written into `output` or emitted through `flush()`, depending on how the implementation is used.

## Dependencies
This header has no include dependencies beyond basic C types already available in decompressor build environments.

## Integration points
It integrates with the generic decompressor detection/signature contract in `decompress/generic.h` and with boot-time or initrd decompressor memory handling.

## Risks
The signature leaves buffer ownership and sizing to the caller and implementation. Incorrect combinations of `len`, `inbuf`, `fill`, `output`, and `flush` can fail at runtime. Error reporting is callback-based rather than typed.

## Test/build signals
Build signal is successful compilation of bzip2 decompressor users. Runtime signals include decompressing known bzip2 streams in both preloaded-buffer and streaming modes and checking `pos` reporting on success and failure.
