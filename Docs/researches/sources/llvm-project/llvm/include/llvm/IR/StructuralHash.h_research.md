# Research: sources/llvm-project/llvm/include/llvm/IR/StructuralHash.h

Source group: `group-006218-9e1e3dc24a2a`
Grouped report: `Docs/researches/groups/group-006218-9e1e3dc24a2a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/StructuralHash.h`
- Declares structural hashing for IR objects: `StructuralHash` overloads for `Function`, `GlobalVariable`, and `Module`, plus `StructuralHashWithDifferences` for function hashing with ignored operands. `FunctionHashInfo` carries the main hash and optional reconstruction aids: `IndexInstrMap` and `IndexOperandHashMapType`.
- Dependencies are `StableHashing.h`, `MapVector`, and `Instruction.h`; integration role is pass-change detection and structural comparison tooling. Study note: the “detailed” mode includes type information, while the “differences” API is aimed at controlled equivalence classes; risk comes from consumers assuming semantic equivalence when this is strictly structural.
