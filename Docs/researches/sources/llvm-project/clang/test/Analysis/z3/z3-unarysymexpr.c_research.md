# Research: sources/llvm-project/clang/test/Analysis/z3/z3-unarysymexpr.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/z3/z3-unarysymexpr.c`
- `Purpose:` Direct z3/unary-symbolic-expression crash regression.
- `Key symbols/config:` Covers `~(x && y)`, `-b == a` where `b` is boolean-like, float unary cases, and pointer deref reports triggered under unary conditions.
- `Dependencies/integration:` Runs under the z3 constraint manager and under crosscheck mode.
- `Risks/study notes:` Comments document the historical root cause: boolean expressions serialized as booleans, then illegally negated, which required boolean-to-bitvector conversion.
