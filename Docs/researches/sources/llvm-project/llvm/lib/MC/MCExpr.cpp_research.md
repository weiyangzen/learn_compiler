# Research: sources/llvm-project/llvm/lib/MC/MCExpr.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCExpr.cpp`
This file implements assembly expression printing, construction, evaluation, and fragment association for `MCExpr` trees. Important pieces are `MCExpr::print`, creation helpers for constant/unary/binary/specifier/symbol-ref nodes, `evaluateAsAbsolute`, `evaluateAsRelocatableImpl`, symbolic-add folding via `evaluateSymbolicAdd`, and `attemptToFoldSymbolOffsetDifference`, all depending heavily on `MCAssembler`, `MCAsmInfo`, `MCValue`, `MCSymbol`, and layout/relaxation state. It is a core integration point between parsing, fixup generation, and object emission; risks are high around Mach-O special cases, linker-relaxable fragments, cyclic variable symbols, target specifier handling, and the distinction between parse-time and final-layout evaluability.
