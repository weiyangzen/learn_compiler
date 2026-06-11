# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiMCAsmInfo.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiMCAsmInfo.cpp`
Purpose: defines Lanai assembler syntax/properties. Important symbols/config: big-endian assembly, `.L` internal prefix, `.weak`, DWARF CFI exceptions, `.section` for BSS, `!` comment syntax, min instruction alignment 4, and `printSpecifierExpr` for `hi(...)`/`lo(...)`. Dependencies/integration: used by asm printer and MC expression formatting. Risks/study notes: `printSpecifierExpr` must stay synchronized with the specifier kinds used in MC lowering and code emission.
