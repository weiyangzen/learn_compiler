# Research: sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCInstPrinter.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCInstPrinter.cpp`
Prints `MCInst` as ARC assembly syntax. It supplies register printing, generic operand printing, expression formatting, memory operand formatting, predicate printing, and U6 immediate validation.

Important behavior:
- Registers are lowercased names from generated tables.
- Symbolic expressions print with `@symbol` syntax and optional `+offset`.
- `printPredicateOperand`, `printBRCCPredicateOperand`, and `printCCOperand` map enum values to textual suffixes.
- `printU6ShiftedBy` asserts encoding validity before printing immediates.

Dependencies:
- Uses `ARCInfo.h` condition-code enums and the generated asm-writer emitter `ARCGenAsmWriter.inc`.

Risks / study notes:
- `printExpr` only handles plain symbol or symbol+constant forms.
- Condition-code mapping is exhaustive only for enums declared in `ARCInfo.h`.
