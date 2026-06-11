# Research: sources/llvm-project/llvm/lib/DebugInfo/DWARF/LowLevel/DWARFCFIProgram.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/LowLevel/DWARFCFIProgram.cpp`
- Purpose: maps DWARF call-frame opcodes to operand kinds and provides typed accessors for decoded instruction operands.
- Important symbols: `CFIProgram::callFrameString`, `operandTypeString`, `Instruction::getOperandAsUnsigned`, `Instruction::getOperandAsSigned`, and static `getOperandTypes()`.
- Dependencies: DWARF opcode constants/stringifiers from `dwarf`, LLVM `Expected`/`createStringError`, and architecture-aware naming via `Arch`.
- Integration role: this is the decoding metadata layer consumed by unwind-row construction code; it turns raw opcode/operand storage into semantically typed values.
- Risks: operand semantics depend on alignment factors from the surrounding `CFIProgram`; zero `codeAlign()`/`dataAlign()` is treated as an error. The opcode table is lazily initialized via function-local statics and must stay aligned with DWARF opcode space.
- Study notes: `OT_FactoredCodeOffset` expands with code alignment in the unsigned accessor, while signed data-offset flavors expand in the signed accessor.
