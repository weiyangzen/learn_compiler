# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegisterUsageInfo.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegisterUsageInfo.h`
Defines storage and pass wrappers for interprocedural physical register usage masks. Key symbols are `PhysicalRegisterUsageInfo`, its legacy wrapper, `PhysicalRegisterUsageAnalysis`, and printer pass; dependencies include module/PM/pass APIs plus `DenseMap` and `TargetMachine`. Integration role: module-level database mapping `Function*` to preserved/clobbered reg masks for IPA-aware register allocation. Risks/study notes: mask convention is inverted (`0` = used/clobbered, `1` = preserved), lifetime is tied to `Function*`, and initialization/finalization matter because the store is mutable across the module pipeline.
