# Research: sources/llvm-project/clang/test/CodeGen/aggregate-assign-call.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/aggregate-assign-call.c`
Purpose: regression test for lifetime marker placement around sret temporaries created during aggregate assignment from function returns, including control-flow with `break`. Important symbols/config: `struct S`, `foo`, `foo_int`, `bar`, `baz`, `__attribute__((optnone))`, `llvm.lifetime.start/end`, and `llvm.memcpy`; integration is stack-temp management in aggregate CodeGen at `-O1` vs `-O0`. Risks/study notes: lifetime.end must dominate all exits from the temporary’s live range; the statement-expression plus `break` case is specifically guarding awkward CFG paths.
