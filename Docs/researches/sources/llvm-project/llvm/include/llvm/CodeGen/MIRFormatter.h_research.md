# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MIRFormatter.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MIRFormatter.h`
- Purpose: target hook interface for MIR printing/parsing of immediates and custom pseudo source values, plus generic IR-value print/parse helpers.
- Important API: virtual `printImm`, `parseImmMnemonic`, `printCustomPseudoSourceValue`, `parseCustomPseudoSourceValue`, static `printIRValue`, `parseIRValue`; default parse hooks `llvm_unreachable`.
- Dependencies/integration: sits in MIR serialization stack with `MachineInstr`, `MachineFunction`, `ModuleSlotTracker`, parser state, and `PseudoSourceValue`.
- Risks/study notes: targets must override parse methods if they emit custom textual MIR; default behavior will crash on unsupported parse paths.
