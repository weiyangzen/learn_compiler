# Research: sources/llvm-project/lld/test/ELF/dead-reloc-in-nonalloc.s

## Purpose
Tests `-z dead-reloc-in-nonalloc=<section_glob>=<value>` for relocations in non-alloc sections that reference discarded code, absolute symbols, or shared-object symbols.

## Important APIs/Data Structures
Uses `.debug_addr`, `.debug_info`, `.not_debug`, ICF/GC-discarded `.text.1`, absolute symbol `bar`, and lld option globs with hex/decimal values.

## Control Flow
The test links with GC and custom tombstone values, compares decimal/hex spellings, checks zero override under ICF, verifies glob matching and last-option-wins, links against a shared object, and exercises invalid parser cases.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-objdump`, `cmp`, and `FileCheck`; companion DSO input is `Inputs/shared.s`.

## Integration Points
Covers non-alloc relocation tombstone policy, option parser/glob matcher, ICF/GC discarded-section handling, DSO relocation handling, and diagnostics.

## Risks
Dead non-alloc relocations are often debug data; wrong tombstones can confuse debuggers, while parser bugs can make command-line behavior ambiguous.

## Test/Build Signals
Section dumps show configured `aaaaaaaa` and `bbbbbbbb` values, zero override behavior, shared-symbol value handling, and precise usage/non-integer/bad-glob errors.
