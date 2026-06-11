# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-create-clause.c

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-create-clause.c`
Purpose: C semantic test for `create` and its deprecated aliases. It validates operands, subarray bounds, invalid expression forms, and the create-specific modifier table: `zero` allowed, `always/alwaysin/alwaysout/readonly` rejected. Integration role: data-clause semantics for allocation-only behavior on combined constructs. Risk/study note: useful as the strictest modifier filter among the data clauses shown here.
