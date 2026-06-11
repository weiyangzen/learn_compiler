# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/LowLevel/DWARFExpression.h

Source group: `group-006185-d586c86324da`
Grouped report: `Docs/researches/groups/group-006185-d586c86324da_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/LowLevel/DWARFExpression.h`
- Purpose: low-level DWARF expression bytecode container and iterator-based decoder for `DW_OP_*` operations.
- Important symbols/config: `Operation` carries opcode, operand-description metadata, raw operands, operand-end offsets, and decode-error state; `iterator` decodes lazily over backing bytes; the expression also stores `AddressSize` and optional DWARF format for ops whose interpretation depends on unit format.
- Dependencies/integration/risk: used by location parsing, CFI expressions, printers, and verifier logic; lazy decode means malformed expressions surface during iteration, and operand encoding tables are the critical semantic center.
