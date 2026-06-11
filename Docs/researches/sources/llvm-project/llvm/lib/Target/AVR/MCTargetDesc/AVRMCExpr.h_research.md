# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCExpr.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCExpr.h`
Purpose: declares AVR target-specific specifier expressions.
Important symbols/configuration: `AVRMCExpr` extends `MCSpecifierExpr`; stores `Negated`; exposes `create`, `getName`, `getFixupKind`, `evaluateAsConstant`, `parseSpecifier`.
Dependencies: `MCExpr`, `AVRFixupKinds`.
Integration role: carrier type for modifier syntax like `lo8(...)`, `gs(...)`, and negated variants through MC.
Risks: constructor/private state assumes all semantic evaluation is delegated through `AVRMCAsmInfo`.
Study notes: this is the typed node representing AVR relocation/modifier syntax.
