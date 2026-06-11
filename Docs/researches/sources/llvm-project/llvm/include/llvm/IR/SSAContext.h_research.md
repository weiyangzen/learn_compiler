# Research: sources/llvm-project/llvm/include/llvm/IR/SSAContext.h

Source group: `group-006218-9e1e3dc24a2a`
Grouped report: `Docs/researches/groups/group-006218-9e1e3dc24a2a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/SSAContext.h`
- Thin LLVM-IR specialization layer for generic SSA utilities. It provides `instrs(const BasicBlock&)` as a range helper and specializes `GenericSSATraits<Function>` with LLVM IR types (`BasicBlock`, `Function`, `Instruction`, `Value*`, `Use`), then aliases `SSAContext = GenericSSAContext<Function>`.
- Dependencies are `GenericSSAContext.h` and `BasicBlock.h`; integration role is enabling reusable SSA algorithms to operate on LLVM IR without duplicating trait glue. Risk is low, but this header relies on existing `BasicBlock` iterator/`Use` definitions and intentionally exposes only trait wiring, not behavior.
