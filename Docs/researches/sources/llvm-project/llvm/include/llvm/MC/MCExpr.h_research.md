# Research: sources/llvm-project/llvm/include/llvm/MC/MCExpr.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCExpr.h`
Purpose: core expression tree for assembler syntax and relocatable evaluation. Important symbols: base `MCExpr`; subclasses `MCConstantExpr`, `MCSymbolRefExpr`, `MCUnaryExpr`, `MCBinaryExpr`, `MCTargetExpr`, `MCSpecifierExpr`; and evaluators like `evaluateAsAbsolute`, `evaluateAsRelocatable`, `evaluateAsValue`, `findAssociatedFragment`. Dependencies: `MCAsmInfo`, `MCAssembler`, `MCValue`, `MCContext`, `MCSymbol`, `raw_ostream`. Integration role: fundamental currency for assembler operands, fixups, relocation expressions, `.set` values, and target-specific relocation specifiers. Risks/study notes: relocatable evaluation only supports restricted symbolic forms; subclass data packs specifier/opcode metadata tightly, so extending kinds must preserve layout assumptions.
