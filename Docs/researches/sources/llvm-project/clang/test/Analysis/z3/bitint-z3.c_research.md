# Research: sources/llvm-project/clang/test/Analysis/z3/bitint-z3.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/z3/bitint-z3.c`
- `Purpose:` Regression for `_BitInt` support in z3 crosscheck conversion.
- `Key symbols/config:` Functions use `_BitInt(35)` and `_BitInt(3)` in conditions and GNU `?:` expressions, then force a reachable warning.
- `Dependencies/integration:` Requires z3 and `crosscheck-with-z3=true`.
- `Risks/study notes:` The key risk is mismatched SMT bitwidth handling.
