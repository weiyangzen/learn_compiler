# Research: sources/llvm-project/lld/test/ELF/debug-names-multi-cus.s

## Purpose
Checks `.debug_names` generation for inputs with multiple compilation units, including LTO-produced objects and a relocatable intermediate containing multiple CU offsets.

## Important APIs/Data Structures
Split-file fixture includes LTO-generated assembly for variables `vb`, `vc`, `vd`, `ve`, and `vf`, namespace scopes, multiple compile units, and lld `--debug-names`.

## Control Flow
The test links separate objects with an existing debug-names input, then repeats after creating `abcd.o` via `ld.lld -r`. `llvm-dwarfdump --debug-info --debug-names` verifies six CU offsets and correct `DW_IDX_compile_unit` values for each variable name.

## Dependencies
Requires x86, `split-file`, `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, and `FileCheck`; also uses `Inputs/debug-names-a.s`.

## Integration Points
Covers lld's CU offset remapping while merging name indexes across regular and relocatable/LTO-style objects.

## Risks
Wrong CU remapping can make name lookup point to the wrong compile unit, especially when one input contributes several CU offsets.

## Test/Build Signals
The generated `.debug_names` lists CU[0] through CU[5] and maps `vb`..`vf` to the checked compile-unit indexes.
