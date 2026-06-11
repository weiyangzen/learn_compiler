# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCMCInstLower.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCMCInstLower.cpp`
Lowers `MachineInstr` to `MCInst` for asm emission. It translates registers, immediates, and symbolic operands into MC-layer equivalents.

Important behavior:
- `LowerSymbolOperand` handles MBBs, globals, block addresses, externals, jump tables, and constant pools.
- Offsets are folded into `MCSymbolRefExpr + MCConstantExpr`; negative offsets are explicitly unsupported by assertion.
- Implicit registers and register masks are dropped during lowering.

Integration:
- Used by ARC asm printing / object emission path through `AsmPrinter`.
- Depends on `AsmPrinter` symbol helpers and `MCContext`.

Risks / study notes:
- The “offset never negative” assumption is worth checking against all relocation-producing ARC operands.
- Lowering is intentionally minimal; target-specific modifiers are absent in this subset.
