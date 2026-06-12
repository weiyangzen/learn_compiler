# Research: sources/linux/include/linux/decompress/unlz4.h

## Purpose
`unlz4.h` declares the LZ4 decompressor entry point for kernel image, initramfs, or ramdisk decompression.

## Important APIs/data structures
The sole API is `unlz4()` with the standard decompressor arguments: input buffer, input length, fill callback, flush callback, output buffer, input position pointer, and error callback.

## Control flow
Generic decompression code selects `unlz4()` for LZ4 streams and calls it in preloaded or streaming mode according to the common decompressor contract.

## Dependencies
The header is standalone and has no explicit include dependencies.

## Integration points
`unlz4()` conforms to `decompress_fn` from `generic.h`, allowing generic dispatch and shared boot decompressor infrastructure.

## Risks
Buffer and callback validity are caller responsibilities. LZ4 streams can be used in constrained early-boot memory contexts, so allocation behavior in the implementation must align with `decompress/mm.h` conventions.

## Test/build signals
Build signal is LZ4 decompressor code compiling against this prototype. Runtime signals include valid LZ4 decompression, corrupt-stream error reporting, streaming input operation, and `pos` updates.
