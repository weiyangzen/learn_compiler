# Research: sources/llvm-project/clang/test/CIR/CodeGen/consteval-aggregate.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/consteval-aggregate.cpp`
- Purpose: checks how CIR handles `consteval` functions returning aggregates when only a field is used.
- Important symbols/config: `retAgg()` returns `Agg{13,17}`; CIR uses a global constant temporary plus `cir.copy`; LLVM uses `llvm.memcpy`; comments note this differs from OGCG’s direct stores.
- Dependencies: aggregate constant materialization and memcpy lowering.
- Integration role: documents a current CIR strategy for consteval aggregate temporaries and flags it as a future unification point.
- Risks: current behavior is known non-final; tests may need updates once CIR matches OGCG’s inline-store strategy.
- Study notes: this is mainly a “current implementation note” test, not a settled ABI/IR design.
