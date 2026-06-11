# Research: sources/llvm-project/clang/test/Analysis/z3/apsint.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/z3/apsint.c`
- `Purpose:` No-diagnostic z3 regressions for APSInt-related cases.
- `Key symbols/config:` One case uses a GNU statement expression inside `_Bool a(void)`; the other uses `_Bool a = b | 0` inside an infinite loop.
- `Dependencies/integration:` Pure `core` on x86_64.
- `Risks/study notes:` Intended only to keep these AST/value forms from crashing the analyzer.
