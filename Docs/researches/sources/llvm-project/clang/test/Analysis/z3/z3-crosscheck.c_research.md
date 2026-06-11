# Research: sources/llvm-project/clang/test/Analysis/z3/z3-crosscheck.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/z3/z3-crosscheck.c`
- `Purpose:` Compares baseline reports with z3-refuted reports and guards several z3 crash paths.
- `Key symbols/config:` `foo()` and `unary()` use contradictory bitwise conditions that should be refuted only with z3 crosscheck; later functions cover pointer-difference reasoning, float unary ops, and unrelated uninitialized diagnostics.
- `Dependencies/integration:` Uses `core,unix.Malloc,debug.ExprInspection` on x86_64.
- `Risks/study notes:` Strong study file for understanding which reports z3 is expected to eliminate versus which unrelated warnings must remain.
