# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiInstPrinter.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiInstPrinter.h`
Purpose: declaration of Lanai asm printer. Important symbols: operand printers, alias-print helpers, generated mnemonic/alias hooks, `getRegisterName`, and `printRegName`. Dependencies/integration: registered in `LanaiMCTargetDesc.cpp`. Risks/study notes: private helper split mirrors `.cpp`; behavior is dominated by custom memory-format printing.
