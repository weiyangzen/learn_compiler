# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCAsmInfo.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCAsmInfo.cpp`
Purpose: defines AVR assembly syntax properties and AVR-specific MC specifier parsing/evaluation.
Important symbols/configuration: `AVRMCAsmInfo` sets ELF asm defaults; `ModifierNames` maps spellings like `lo8`, `pm_hi8`, `gs`; `AVRMCExpr::parseSpecifier()`, `getName()`, `getFixupKind()`, `evaluateAsInt64()`; `printSpecifierExpr()`; `evaluateAsRelocatableImpl()` attaches `S_PM` to relocatable symbols when needed.
Dependencies: `AVRMCExpr`, MC expression/assembler APIs.
Integration role: centralizes textual modifier syntax and constant-folding rules for AVR reloc/modifier expressions.
Risks: modifier support is selective; unsupported specifier states hit `llvm_unreachable`. `evaluateAsInt64()` always returns masked low 8 bits, appropriate for these modifiers but easy to misuse conceptually.
Study notes: key file for understanding how `lo8(symbol)` and `pm(...)` travel through MC.
