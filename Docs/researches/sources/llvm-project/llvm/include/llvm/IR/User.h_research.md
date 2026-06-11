# Research: sources/llvm-project/llvm/include/llvm/IR/User.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/User.h`
- Purpose: defines `llvm::User`, the `Value` subclass for nodes that own operands (`Instruction`, `Constant`, etc.).
- Important symbols: custom allocation markers distinguish hung-off operands vs co-allocated intrusive operands and optional descriptor bytes; constructor initializes `Use` objects in-place; operand accessors include `getOperand`, `setOperand`, `getOperandUse`, iterators over `Use` and `Value*`, `dropAllReferences`, `replaceUsesOfWith`, `isDroppable`.
- Dependencies/integration: inherits `Value`, embeds or points to `Use` arrays, relies on `OperandTraits` for subclass-specific operand layout, and enforces mutation restrictions on constants in `setOperand`.
- Risks/study notes: allocation mode is part of object invariants; `NumUserOperands` is packed into `Value`; hung-off operand users must manage operand counts manually; descriptor and hung-off uses are mutually exclusive; `dropAllReferences` is a destructive pre-delete step, not a general mutation API.
