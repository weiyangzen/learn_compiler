# Research: sources/llvm-project/bolt/test/X86/double-rel.s

## Purpose
This test verifies BOLT's disassembler can symbolize both operands of instructions that may carry up to two relocations.

## Important APIs/Data Structures
The central data symbol is `VAR` at the linked data address, and `_start` contains four `movq` forms combining literal `0x80000` and symbolic `VAR` operands.

## Control Flow
`_start` executes the four moves and returns. The test is about operand interpretation, not application behavior.

## Dependencies
It depends on system Linux, `llvm-mc`, `ld.lld` with fixed image/data addresses, `llvm-bolt --relocs --print-disasm`, `llvm-objdump`, and `FileCheck`.

## Integration Points
It exercises BOLT relocation parsing and printed disassembly for instructions with both immediate and memory relocation sites.

## Risks
If BOLT tracks only one relocation per instruction, it can symbolize one operand and lose the other. If it guesses from raw values, it can confuse constants with symbol references.

## Test/Build Signals
BOLT printed disassembly must show `movq $VAR, 0x80000`, `movq $0x80000, VAR`, and `movq $VAR, VAR`, while objdump of the original still shows raw `0x80000` values.

