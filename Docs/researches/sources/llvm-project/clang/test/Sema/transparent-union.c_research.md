# Research: sources/llvm-project/clang/test/Sema/transparent-union.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/transparent-union.c`
- Purpose: broad validation of transparent-union semantics, redeclarations, alignment/size restrictions, incomplete members, vector members, and call conversions.
- Important symbols/configuration: `TU`, `TU1..TU6`, `f*` redeclaration tests, `caller`, `pr15134*`, `pr30520*`; diagnostics cover both transparent-union usage and attribute invalidation.
- Dependencies/integration: `%clang_cc1 -Wgnu-flexible-array-union-member -verify`; exercises ABI-relevant first-field layout constraints.
- Risks/study notes: one of the denser attribute tests; study the “first field controls ABI compatibility” rule and when the attribute is ignored rather than hard-erroring.
