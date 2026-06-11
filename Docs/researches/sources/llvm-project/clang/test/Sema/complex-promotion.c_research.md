# Research: sources/llvm-project/clang/test/Sema/complex-promotion.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/complex-promotion.c`
Purpose: no-diagnostics test for usual arithmetic conversions involving imaginary literals and scalar real types. It uses `__builtin_classify_type` and `sizeof` to prove promoted result types.
Important symbols/config: globals `a`, `d`, `g`; arrays `b`, `c`, `h`, `i`; `__typeof__(d + 1i) e`. Integration role: guards result-type computation for mixed real/imaginary expressions. Risks/study notes: very compact but ABI-relevant because `sizeof(e)` asserts complex-double layout.
