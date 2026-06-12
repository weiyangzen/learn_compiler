# Research: sources/llvm-project/lld/test/ELF/debug-dead-reloc-icf.s

## Purpose
Checks debug relocations when identical code folding discards one section in favor of another, with different policies for `.debug_info` and `.debug_line`.

## Important APIs/Data Structures
Uses `--icf=all`, folded `.text.1`, `.debug_info` absolute references, and `.debug_line` entries associated with folded functions.

## Control Flow
After linking with ICF, `llvm-objdump -s` checks `.debug_info` gets a tombstone for the folded-away reference while `.debug_line` resolves both entries to the canonical function address.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-objdump`, and `FileCheck`.

## Integration Points
Covers the boundary between ICF, debug address tombstoning, and debugger-friendly line table preservation.

## Risks
Tombstoning `.debug_line` would prevent breakpoints on folded-in functions; preserving `.debug_info` ownership ranges incorrectly can confuse CU range consumers.

## Test/Build Signals
`.debug_info` shows a live address then zero/tombstone bytes, while `.debug_line` contains the same canonical address twice.
