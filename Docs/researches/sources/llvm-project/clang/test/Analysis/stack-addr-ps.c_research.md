# Research: sources/llvm-project/clang/test/Analysis/stack-addr-ps.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/stack-addr-ps.c`
Purpose: exercises `core.StackAddressEscape` in C for returned locals, parameters, compound literals, `alloca`, blocks, and pointer-to-pointer leaks. Important symbols include `f1/f2/f3`, block-return cases, `top_level_leaking`, nested caller/callee propagation, and a final no-crash case with a symbol lacking an origin region. Integration role is both warning quality and checker robustness; study note: diagnostics intentionally overlap CSA and compiler `-Wreturn-stack-address` styles.
