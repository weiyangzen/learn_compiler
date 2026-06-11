# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiInstPrinter.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiInstPrinter.cpp`
Purpose: prints `MCInst` to Lanai assembly syntax, including custom aliases for increment/decrement memory forms. Important symbols: `printAlias`, `printMemoryLoadIncrement`, `printMemoryStoreIncrement`, operand printers for memory/immediates/conditions, and `printInst`. Dependencies/integration: uses generated asm-writer support, `LPAC` ALU-code helpers, and `LanaiMCAsmInfo` for expression printing. Risks/study notes: printer infers alias spellings from operand 3 ALU mode plus offset magnitude/sign; if instruction builders/emitter disagree on those conventions, printed asm will be misleading.
