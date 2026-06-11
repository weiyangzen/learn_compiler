# Research: sources/llvm-project/clang/test/Analysis/yaccignore.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/yaccignore.c`
- `Purpose:` Verifies default suppression of diagnostics in Bison-generated files.
- `Key symbols/config:` The “A Bison parser” banner marks the file as generated; `foo()` only reports reachability when `ignore-bison-generated-files=false`.
- `Dependencies/integration:` Uses `core,debug.ExprInspection`.
- `Risks/study notes:` Good for understanding analyzer file-origin filtering behavior.
