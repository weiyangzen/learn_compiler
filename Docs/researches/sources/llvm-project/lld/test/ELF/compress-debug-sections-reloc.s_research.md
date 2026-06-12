# Research: sources/llvm-project/lld/test/ELF/compress-debug-sections-reloc.s

## Purpose
Checks that debug-section compression occurs after relocations are applied, preserving relocated `.debug_str` content.

## Important APIs/Data Structures
Uses `.debug_str` labels `C` and `D`, a relocation from `.debug_info` to `.debug_str`, and lld `--compress-debug-sections=zlib` with fixed image/text bases.

## Control Flow
This object and `Inputs/compress-debug.s` are linked with zlib compression. `llvm-dwarfdump -debug-str` decompresses and displays strings so FileCheck can confirm relocated string ordering and contents.

## Dependencies
Requires x86 and zlib plus `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, and `FileCheck`; companion input is `Inputs/compress-debug.s`.

## Integration Points
Touches relocation application, debug-string merging, zlib compression, and DWARF consumer visibility.

## Risks
Compressing before relocation or mishandling offsets can corrupt debug strings while section headers still look valid.

## Test/Build Signals
The decompressed `.debug_str` contains `D` at offset 0 and `C` at offset 4.
