# Research: sources/linux/lib/842/Makefile

## Purpose
This Makefile maps 842 compression Kconfig symbols to the two software implementation objects in `lib/842/`.

## Important APIs and data structures
There are no runtime APIs or data structures. The important build variables are `obj-$(CONFIG_842_COMPRESS)` and `obj-$(CONFIG_842_DECOMPRESS)`, which add `842_compress.o` and `842_decompress.o` respectively.

## Control flow
Kbuild evaluates this file only when the parent `lib/Makefile` descends into `842/`. If the relevant config symbol is built-in, the object is linked into the kernel image; if modular, it is built as module content according to normal Kbuild rules.

## Dependencies
The file depends on the parent `sources/linux/lib/Makefile` entries that add `842/` for either 842 symbol. The symbols themselves are declared in `sources/linux/lib/Kconfig` and select `CRC32`, which the C files require for stream CRC generation and verification.

## Integration points
This file is the final build bridge between `CONFIG_842_COMPRESS`/`CONFIG_842_DECOMPRESS` and the implementation files. It permits either compressor or decompressor to be built independently.

## Risks
Because both parent and child Makefiles contain config-conditioned entries, a mismatch could silently skip an object or descend into the directory without building the expected implementation. New 842 support files would need matching object entries here.

## Test/build signals
`make` with `CONFIG_842_COMPRESS=y/m` should compile `842_compress.o`; `CONFIG_842_DECOMPRESS=y/m` should compile `842_decompress.o`. A build with both disabled should not build objects from this directory.
