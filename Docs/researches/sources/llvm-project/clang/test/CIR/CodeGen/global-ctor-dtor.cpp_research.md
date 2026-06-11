# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-ctor-dtor.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-ctor-dtor.cpp`
- Purpose: verifies lowering of `constructor`/`destructor` function attributes, including priority values, into CIR module metadata and LLVM global ctor/dtor arrays.
- Important symbols: `foo`, `foo2`, `foo3`, `foo4`, external `bar`, module attrs `cir.global_ctors` and `cir.global_dtors`.
- Dependencies/integration: checks pre-LoweringPrepare function attrs (`global_ctor`, `global_dtor`) and post-lowering module-level aggregation, matching LLVM `@llvm.global_ctors/dtors`.
- Risks/study notes: does not test execution order beyond encoded priority numbers; function bodies are intentionally trivial.
