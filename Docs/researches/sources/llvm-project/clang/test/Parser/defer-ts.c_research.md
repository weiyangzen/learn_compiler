# Research: sources/llvm-project/clang/test/Parser/defer-ts.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/defer-ts.c`
- Purpose: parser coverage for the experimental C `defer` TS syntax enabled by `-fdefer-ts`.
- Key details: macro aliasing (`#define defer _Defer`) and direct `_Defer` spelling are both tested over expressions, compound statements, control statements, nesting, attributes, empty-body warnings, and illegal labeled/declaration substatements.
- Integration/risk/study notes: this is mostly syntactic lowering/validation. Recovery around `defer` followed by declarations or labels is the main risk.
