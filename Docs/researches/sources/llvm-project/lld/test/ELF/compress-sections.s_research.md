# Research: sources/llvm-project/lld/test/ELF/compress-sections.s

## Purpose
Comprehensively tests generic `--compress-sections` pattern matching, backend selection, precedence over debug compression, relocation-preserving compression, and parse errors.

## Important APIs/Data Structures
Uses section globs such as `*0=zlib`, `.debug_str=zstd:3`, and `.debug*=zlib-gabi`; sections include alloc `foo0/foo1`, non-alloc `nonalloc0/nonalloc1/smallc0`, and merge-string `.debug_str`.

## Control Flow
Multiple links check no-op override behavior, zlib/zstd compressed output headers, symbol values into compressed sections, option precedence, alloc-section rejection, malformed patterns, invalid values, invalid levels, and backend error propagation.

## Dependencies
Requires x86, zlib, and zstd plus `llvm-mc`, `ld.lld`, `llvm-readelf`, and `FileCheck`.

## Integration Points
Targets lld's generic section-compression option parser, glob matcher, relocation accounting for non-alloc compressed sections, and compression backend adapters.

## Risks
The most sensitive areas are section address/value accounting after compression, precedence between `--compress-sections` and `--compress-debug-sections`, and diagnostics for malformed user input.

## Test/Build Signals
Expected outputs include uncompressed alloc sections, compressed non-alloc/debug sections with `C` flags and correct compression header bytes, stable local symbols, and precise errors for alloc compression, parse failures, bad glob, bad value, and bad levels.
