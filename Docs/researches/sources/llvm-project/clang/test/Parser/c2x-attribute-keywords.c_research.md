# Research: sources/llvm-project/clang/test/Parser/c2x-attribute-keywords.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/c2x-attribute-keywords.c`
Purpose: tests C2x keyword-style attributes for AArch64 SME (`__arm_streaming`, `__arm_inout("za")`) in many invalid placements. It applies them to enums, structs, unions, declarators, K&R functions, statements, labels, and malformed parenthesized spellings, mostly expecting specific diagnostics. Integration role is enforcing that these attribute keywords apply only to non-K&R function types.
