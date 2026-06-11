# Research: sources/llvm-project/llvm/include/llvm/IR/IRBuilderFolder.h

Source group: `group-006202-a969819e07ba`
Grouped report: `Docs/researches/groups/group-006202-a969819e07ba_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IRBuilderFolder.h`
- Purpose: declares `IRBuilderFolder`, the abstract constant-folding interface used by `IRBuilder`.
- Important symbols/configuration: pure virtual `Fold*` methods for binary/unary ops, compares, GEP, select, aggregate/vector extraction/insertion, shuffle, casts, and binary intrinsics; plus constant-only pointer cast creation helpers.
- Dependencies: depends on core IR types (`Value`, `Type`, `Instruction`, `CmpInst`, `FastMathFlags`) and `GEPNoWrapFlags`.
- Integration role: `IRBuilderBase` delegates simplification decisions here before materializing instructions. Different implementations (`ConstantFolder`, `TargetFolder`, `NoFolder` per comment) let the same builder API behave with more or less folding.
- Risks: folding must preserve exact semantics, including nowrap, exactness, FMF, and GEP flags. A bad folder implementation changes IR generation behavior globally without call sites noticing.
- Study notes: this interface is small but central to understanding why many `IRBuilder` helpers may return an existing `Value` or `Constant` instead of a new instruction. The comment has a typo (`NoFoler`), but the intent is clear.
