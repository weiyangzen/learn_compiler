# Research: sources/llvm-project/llvm/include/llvm/Support/X86DisassemblerDecoderCommon.h

Source group: `group-006238-e52267ade57e`
Grouped report: `Docs/researches/groups/group-006238-e52267ade57e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/X86DisassemblerDecoderCommon.h`
Shared schema header for X86 disassembler table generation and runtime decode. The major content is a large taxonomy: instruction table symbol names, `attributeBits`, the generated `InstructionContext` enum from `INSTRUCTION_CONTEXTS`, opcode-map selection via `OpcodeType`, ModR/M dispatch categories, operand encodings/types, `OperandSpecifier`, and `DisassemblerMode`. Integration role is high: both generator and decoder must stay bit-for-bit aligned on these enums/macros; main risk is silent breakage if generated tables or decoder logic disagree on ranks, enum ordering, or prefix-combination semantics.
