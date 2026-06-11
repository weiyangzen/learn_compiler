# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TileShapeInfo.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TileShapeInfo.h`
Purpose: small AMX-specific helper that pairs row/column machine operands into a comparable tile “shape” abstraction for tile config and register allocation. Important symbols/configuration: `ShapeT` stores `MachineOperand *Row`, `*Col`, cached immediate values `RowImm` / `ColImm`, equality based first on source regs then on deduced immediates, and `deduceImm` which walks `MRI->def_operands` and accepts `isMoveImmediate()` defs. Dependencies are MIR operands/instructions/register info. Integration role: auxiliary metadata for X86 AMX pseudos, later used by `VirtRegMap` shape tracking. Risks/study notes: equality is intentionally narrow and assumes well-formed single-immediate-def shapes; the TODO about copy propagation signals incomplete canonicalization, so shape matching may miss equivalent values unless defs are simple moves.
