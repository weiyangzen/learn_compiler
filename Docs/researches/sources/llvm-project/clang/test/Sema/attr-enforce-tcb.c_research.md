# Research: sources/llvm-project/clang/test/Sema/attr-enforce-tcb.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-enforce-tcb.c`
Purpose: core C semantic test for trusted computing base call restrictions. Important symbols are `foo1`..`foo12`, with functions placed in one or more TCBs or leaf TCBs and then calling each other to trigger or suppress warnings. Integration role: checks the call graph analysis that enforces TCB isolation, including merging attributes from multiple redeclarations. Study note: builtins and unevaluated `__typeof(foo11())` uses are intentionally excluded from warnings.
