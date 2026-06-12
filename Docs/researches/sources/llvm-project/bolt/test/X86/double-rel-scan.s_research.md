# Research: sources/llvm-project/bolt/test/X86/double-rel-scan.s

## Purpose
This test checks BOLT can use relocations to distinguish immediate constants from symbol references when one instruction has two relocation-capable operands, even in code not selected for optimization.

## Important APIs/Data Structures
The important symbols are `foo` and `_start`. The four `movq` instructions combine literal `0x80000` and symbol `foo` as immediate and memory operands.

## Control Flow
`foo` only returns. `_start` executes four moves, each identical in raw pre-BOLT disassembly, then returns.

## Dependencies
The test depends on system Linux, `llvm-mc`, `ld.lld`, `llvm-bolt --relocs --funcs=foo`, `llvm-objdump`, and `FileCheck`.

## Integration Points
It targets relocation scanning and symbolization for instructions outside the set of functions BOLT actively rewrites.

## Risks
Without relocation-aware operand classification, BOLT can either miss updates to references to relocated `foo` or wrongly rewrite literal constants that happen to equal the old address.

## Test/Build Signals
Pre-BOLT objdump shows all operands as `0x80000`. Post-BOLT objdump must update only operands backed by `foo` relocations and show `foo` relocated after `_start`.

