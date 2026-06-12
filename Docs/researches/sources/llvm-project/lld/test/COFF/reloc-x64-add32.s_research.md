# Research: sources/llvm-project/lld/test/COFF/reloc-x64-add32.s

## Purpose
Verifies that x64 `ADDR32` relocations are collected into PE `HIGHLOW` base relocations when large-address-aware mode is disabled.

## Important APIs/Data Structures
`llvm-mc`, `lld-link /LARGEADDRESSAWARE:NO`, `llvm-readobj --coff-basereloc`, `ADDR32`, and PE `HIGHLOW` relocation entries.

## Control Flow
The assembly is linked as a 64-bit executable with large-address-aware disabled, then the base relocation table is dumped.

## Dependencies
Uses x86_64 COFF relocation lowering and PE base relocation table emission.

## Integration Points
Covers compatibility behavior where 32-bit absolute relocations in 64-bit images still require loader fixups.

## Risks
Omitting the base relocation can leave absolute addresses unadjusted when the image is rebased.

## Test/Build Signals
The readobj output must show a `COFF-x86-64` image and a `BaseReloc` entry of type `HIGHLOW`.
