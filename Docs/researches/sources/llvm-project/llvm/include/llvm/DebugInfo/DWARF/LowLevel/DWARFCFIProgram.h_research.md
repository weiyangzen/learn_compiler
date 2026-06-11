# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/LowLevel/DWARFCFIProgram.h

Source group: `group-006185-d586c86324da`
Grouped report: `Docs/researches/groups/group-006185-d586c86324da_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/LowLevel/DWARFCFIProgram.h`
- Purpose: low-level parser and container for DWARF Call Frame Information instructions, independent of higher-level frame-entry storage.
- Important symbols/config: `CFIProgram::Instruction` stores opcode, up to three operands, and optional embedded `DWARFExpression`; templated `parse` handles primary and extended CFA opcodes, LEB/address encodings, and EH expression operands; `OperandType` tables support printing/validation.
- Dependencies/integration/risk: used by `DWARFDebugFrame` and unwind-table builders; this is ABI-relevant logic because unwind semantics depend on correctly parsing opcode encodings and data/code alignment factors.
