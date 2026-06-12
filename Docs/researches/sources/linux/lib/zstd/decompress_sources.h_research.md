# Research: sources/linux/lib/zstd/decompress_sources.h

## Purpose

`decompress_sources.h` is a source aggregator that includes all `.c` files required for Zstd decompression into a single translation unit. It is used by `lib/decompress_unzstd.c` for kernel decompression scenarios.

## Important APIs and Data Structures

- `ZSTD_DISABLE_ASM` is defined before including sources so the decompressor does not depend on separate Huffman assembly.
- Included common sources provide debug, entropy, error, FSE, and shared Zstd helpers.
- Included decompression sources provide Huffman decoding, dictionary handling, frame decompression, block decompression, and Linux module wrapper symbols.

## Control Flow

This file has build-time inclusion flow rather than runtime flow. The preprocessor defines the no-assembly mode and then textually includes each dependency source in dependency order so one translation unit contains the complete decompressor.

## Dependencies

The include order depends on relative paths under `lib/zstd`: common helpers first, then decompression implementation files, then `zstd_decompress_module.c`. It assumes these files can be safely included together with internal static symbols scoped to the combined translation unit.

## Integration Points

The integration point is kernel decompression, where normal module/object linkage may not be available. By aggregating sources, early boot or decompressor users can compile a self-contained Zstd decompressor.

## Risks

Textually including `.c` files can expose ordering issues, macro leakage, duplicate definitions, or mismatched assumptions compared with normal object compilation. Disabling Huffman assembly is required here; forgetting it would require assembly objects that this inclusion model does not provide.

## Test and Build Signals

Build signals include successful compilation of the including decompressor translation unit and absence of duplicate symbol errors. Runtime signals include successful kernel Zstd decompression in environments where the normal module layout is unavailable.
