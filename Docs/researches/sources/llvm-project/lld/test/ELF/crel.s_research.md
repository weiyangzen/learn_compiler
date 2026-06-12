# Research: sources/llvm-project/lld/test/ELF/crel.s

## Purpose
Covers x86-64 CREL input handling for executable links and `--emit-relocs`, including code, data, rodata, and `.eh_frame` relocations.

## Important APIs/Data Structures
Uses `llvm-mc -crel`, `R_X86_64_PLT32`, `R_X86_64_PC32`, `R_X86_64_PC64`, `R_X86_64_64`, `R_X86_64_RELATIVE`, `.crel.*` output sections, CFI-generated `.eh_frame`, and merge-string `.rodata`.

## Control Flow
Two CREL objects are linked into a PIE and disassembled to verify relocated calls and addresses. A second link with `--emit-relocs` checks that relocation sections are emitted as `.crel.data`, `.crel.eh_frame`, and `.crel.rodata` with precise addends.

## Dependencies
Requires x86, `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readelf`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
Exercises lld's CREL reader, relocation scanner, dynamic relative relocation generation, unwind relocation handling, and emitted relocation writer.

## Risks
CREL decoding bugs can affect addend sign extension, merged-section offsets, FDE initial locations, or emitted relocation section naming.

## Test/Build Signals
The PIE disassembly shows calls to `foo`, `.data` has a relative relocation with high-bit addend, FDE PCs are relocated, and `--emit-relocs` prints checked `.crel.*` entries.
