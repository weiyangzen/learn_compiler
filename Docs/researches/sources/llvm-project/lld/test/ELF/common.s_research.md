# Research: sources/llvm-project/lld/test/ELF/common.s

## Purpose
Documents baseline allocation, ordering, alignment, and symbol metadata for multiple x86-64 common symbols in `.bss`.

## Important APIs/Data Structures
Uses `.comm sym1`, `sym2`, `sym3`, and `sym4` with differing sizes and alignments plus a minimal `_start` symbol. The companion input adds pressure on layout.

## Control Flow
This file and `Inputs/common.s` are assembled and linked. `llvm-readobj --symbols -S` verifies `.bss` type, flags, size, alignment, and each common symbol's value, size, type, binding, and section.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-readobj`, and `FileCheck`; companion file is `Inputs/common.s`.

## Integration Points
Exercises lld's common-symbol sorting/alignment and `.bss` output section construction.

## Risks
Changing common allocation order or alignment can silently break ABI assumptions and alter the checked fixed addresses.

## Test/Build Signals
`.bss` must be `SHT_NOBITS`, writable/alloc, size 36, alignment 16, with `sym1..sym4` laid out at the checked addresses and sizes.
