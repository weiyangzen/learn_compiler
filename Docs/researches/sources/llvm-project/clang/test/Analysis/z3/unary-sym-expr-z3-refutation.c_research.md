# Research: sources/llvm-project/clang/test/Analysis/z3/unary-sym-expr-z3-refutation.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/z3/unary-sym-expr-z3-refutation.c`
- `Purpose:` No-crash regression for z3 refutation involving unary symbolic expressions after casts.
- `Key symbols/config:` Multiple runs vary symbolic-cast support and z3 crosscheck; `k()` computes `j += -h < 0` where `j` is uninitialized.
- `Dependencies/integration:` Requires z3 for the crosscheck runs.
- `Risks/study notes:` The warning itself is from uninitialized assignment; the real target is stability of unary-minus serialization.
