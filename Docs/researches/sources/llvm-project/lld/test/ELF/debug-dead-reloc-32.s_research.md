# Research: sources/llvm-project/lld/test/ELF/debug-dead-reloc-32.s

## Purpose
32-bit x86 variant of dead debug relocation handling, verifying tombstone values for discarded symbols in `.debug_*` sections.

## Important APIs/Data Structures
Uses an excluded `.text.1` section, 32-bit `.debug_loc`, `.debug_ranges`, `.debug_addr`, COMDAT `.debug_info`, and `.debug_names` references, plus `-z dead-reloc-in-nonalloc` overrides.

## Control Flow
The object is linked normally to observe default tombstones, then relinked with per-section override values. `llvm-objdump -s` checks raw bytes.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-objdump`, and `FileCheck`.

## Integration Points
Covers 32-bit relocation width handling in lld's dead-debug-relocation code and override truncation/materialization.

## Risks
Using 64-bit assumptions in 32-bit output can produce incorrect tombstones or reserved range-list values.

## Test/Build Signals
Defaults are `1` for loc/ranges, `0` for debug_addr, and `ffffffff` for debug_names; overrides produce `2a000000` and `feffffff`.
