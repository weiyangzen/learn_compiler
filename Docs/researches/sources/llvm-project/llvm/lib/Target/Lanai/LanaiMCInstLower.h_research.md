# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiMCInstLower.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiMCInstLower.h`
Purpose: declaration for MachineInstr-to-MCInst lowering utility. Important symbols: `Lower`, `LowerSymbolOperand`, and per-symbol-kind lookup methods. Dependencies/integration: couples `AsmPrinter` and `MCContext` to Lanai-specific symbol formatting. Risks/study notes: thin wrapper; real behavior is in the `.cpp`.
