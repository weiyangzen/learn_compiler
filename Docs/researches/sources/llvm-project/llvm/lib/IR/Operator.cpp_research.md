# Research: sources/llvm-project/llvm/lib/IR/Operator.cpp

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/Operator.cpp`
Purpose: out-of-line logic for generic operator/property queries and GEP offset analysis. Important symbols: `Operator::hasPoisonGeneratingFlags/Annotations`, `GEPOperator` source/result type and offset accumulation helpers, `FastMathFlags::print`, and `FPMathOperator::getFastMathFlagsImpl`.
Dependencies/integration: relies on opcode-class casts, `DataLayout`, GEP iterators, intrinsic IDs, and constant/int range math. Risks/study notes: GEP offset helpers intentionally bail on scalable types and many non-constant cases; poison-generation logic encodes semantic subtleties passes must respect when transforming flagged instructions.
