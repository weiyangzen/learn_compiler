# Research: sources/llvm-project/clang/test/Analysis/unary-sym-expr-no-crash.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/unary-sym-expr-no-crash.c`
- `Purpose:` No-crash regression for unary symbolic expressions after integer casts.
- `Key symbols/config:` Runs twice with `support-symbolic-integer-casts=false/true`, `eagerly-assume=false`; `crash()` narrows `long c` into `int b` and branches on `-b`.
- `Dependencies/integration:` Pure stability coverage for `core,debug.ExprInspection`.
- `Risks/study notes:` Expected outcome is no diagnostics in either configuration; the only contract is “don’t crash”.
