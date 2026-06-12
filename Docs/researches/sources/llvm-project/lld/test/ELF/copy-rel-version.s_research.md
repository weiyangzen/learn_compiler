# Research: sources/llvm-project/lld/test/ELF/copy-rel-version.s

## Purpose
Tests copy relocation of versioned symbols when a DSO exports both default and non-default versions/aliases.

## Important APIs/Data Structures
Uses a version script defining `v1`, `v2`, and `v3`, companion DSO data from `Inputs/copy-rel-version.s`, and `llvm-objcopy --redefine-sym foo=foo@v1` to target a non-default version.

## Control Flow
The default-version executable link is checked for a single `foo@v3` dynamic symbol. The renamed-object link is checked for `foo@v1` and `foo@v3` sharing the same copied address with different sizes.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-objcopy`, `llvm-readelf`, and `FileCheck`; companion input is `Inputs/copy-rel-version.s`.

## Integration Points
Covers versioned symbol resolution, copy relocation allocation, version alias emission, and dynamic symbol table generation.

## Risks
Incorrect version matching can copy relocate the wrong symbol version or lose aliases needed by runtime symbol binding.

## Test/Build Signals
Default copy relocation emits only `foo@v3` size 12; non-default request emits same-address `foo@v1` size 4 and `foo@v3` size 12.
