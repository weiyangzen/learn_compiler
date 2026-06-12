# Research: sources/llvm-project/lld/test/ELF/compressed-debug-input.s

## Purpose
Verifies lld can consume zlib-compressed debug sections from both little-endian x86-64 and big-endian PowerPC64 inputs and emit normal uncompressed debug output when not asked to recompress.

## Important APIs/Data Structures
Uses compressed `.debug_str` with `SHF_COMPRESSED`, `SHF_MERGE`, and `SHF_STRINGS`, with endian-sensitive compressed section headers produced by `llvm-mc`.

## Control Flow
The source is assembled twice with zlib compression for x86-64 and PowerPC64. `llvm-readobj` validates compressed input headers, then shared links produce outputs whose `.debug_str` section data is checked as plain strings.

## Dependencies
Requires zlib, PowerPC, and x86 support plus `llvm-mc`, `ld.lld`, `llvm-readobj`, and `FileCheck`.

## Integration Points
Exercises cross-endian compressed-section decoding, debug string merging, and non-recompressed output emission.

## Risks
Endian mistakes in `Elf_Chdr` decoding can corrupt sizes or alignments; merge-string flags must survive decompression.

## Test/Build Signals
Inputs show `.debug_str` with `SHF_COMPRESSED`; outputs show uncompressed `.debug_str` size 69 with the expected five strings.
