# Research: sources/llvm-project/clang/test/CodeGen/conditional-gnu-ext.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/conditional-gnu-ext.c`
- Purpose: tests GNU omitted-middle conditional operator `x ?: y`, including scalar, pointer, and `_Complex int` cases, with a side-effect-safety regression.
- Important symbols/configuration: `foo`, `test`, `test1`, `getComplex`, `complx`; `getComplex` increments `count` and aborts on second evaluation to prove the lhs is evaluated once.
- Dependencies/integration/risk/study notes: integration point is GNU extension semantics in CodeGen; the complex case is especially useful because it checks truthiness and result forwarding for aggregate-like scalar pairs.
