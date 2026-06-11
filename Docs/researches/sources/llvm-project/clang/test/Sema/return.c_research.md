# Research: sources/llvm-project/clang/test/Sema/return.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/return.c`
Large return-analysis regression suite. It covers bare `return` mismatches, noreturn callees in expressions, short-circuit flow, switches, infinite loops, blocks, static inline analysis, ignored qualifiers on return types, enum-switch exhaustiveness, `__builtin_unreachable`/`__builtin_assume`, and statement-expression returns. This is a central CFG and diagnostic behavior file; changes here often reflect return-path analysis shifts.
