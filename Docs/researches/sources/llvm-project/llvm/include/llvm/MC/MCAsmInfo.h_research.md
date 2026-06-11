# Research: sources/llvm-project/llvm/include/llvm/MC/MCAsmInfo.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCAsmInfo.h`
Purpose: large base configuration object for assembly syntax, directives, object-format quirks, EH/DWARF behavior, and integrated-assembler policy. Important symbols: numerous protected configuration fields, `AtSpecifier` support, reserved-identifier tracking, accessors for syntax/data/debug features, and extension hooks like `printSwitchToSection`, `getExprForPersonalitySymbol`, and `printSpecifierExpr`. Dependencies: `MCDirectives`, `MCTargetOptions`, `MCExpr`/`MCSpecifierExpr`, `Triple`, dense maps/sets. Integration role: almost every asm parser/printer/streamer path queries this object to decide textual syntax and feature availability. Risks/study notes: it is stateful beyond pure target constants (`BinutilsVersion`, IA toggles, reserved identifiers); many semantics derive from combinations of booleans, so derived classes must set coherent clusters rather than isolated flags.
