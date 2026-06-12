# Research: sources/llvm-project/lld/test/ELF/copy-rel-alias.s

## Purpose
Tests copy relocations for aliased DSO object symbols, including weak aliases and aliases that also need GOT entries.

## Important APIs/Data Structures
Split sources define executable references to `a1`, `b1`, `b2`, weak aliases `a2/b1`, and DSO data aliases `a1/a2` and `b1/b2/b3`.

## Control Flow
The DSO is linked, then executable links are run normally and with `--gc-sections -pie`. `llvm-readelf -S -r --dyn-syms` checks `.bss`, copy/GLOB_DAT relocation ordering, and alias symbol values/sizes/bindings.

## Dependencies
Requires x86, `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, and `FileCheck`.

## Integration Points
Covers lld's copy relocation allocation for aliases, weak/global binding propagation, GOT coexistence, and GC/PIE interactions.

## Risks
Aliases may be assigned separate storage, lose weak binding, or get inconsistent dynamic relocations if copy relocation canonicalization is wrong.

## Test/Build Signals
The output has copy relocations for `a1` and `b1`, GLOB_DAT entries for GOT users, and dynamic symbols with shared addresses matching the checked alias groups.
