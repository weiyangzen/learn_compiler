# Research: sources/linux/include/linux/decompress/unxz.h

## Purpose
`unxz.h` declares the XZ decompressor wrapper used for compressed kernel, initramfs, and initrd data.

## Important APIs/data structures
The public API is `unxz(unsigned char *in, long in_size, long (*fill)(void *dest, unsigned long size), long (*flush)(void *src, unsigned long size), unsigned char *out, long *in_used, void (*error)(char *x))`.

## Control flow
The caller supplies a complete XZ input buffer or a `fill()` callback, and either an output buffer or `flush()` callback. The decompressor reports consumed input through `in_used` and failures through the integer return value and error callback.

## Dependencies
This wrapper header is standalone and uses a permissive 0BSD SPDX tag, unlike the GPL-tagged decompressor headers around it.

## Integration points
`unxz()` follows the same functional shape as `decompress_fn`, allowing generic decompressor dispatch and boot-time decompression use.

## Risks
XZ decompression can be memory-sensitive; callers in early boot must provide memory according to implementation requirements. Truncated streams require valid `fill()` behavior, and callback misuse can surface as decompression failure rather than compile-time errors.

## Test/build signals
Build signal is XZ decompressor code compiling against this wrapper. Runtime signals include kernel/initrd XZ decompression, corrupt stream diagnostics, and correct `in_used` accounting.
