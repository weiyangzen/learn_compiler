# Research: sources/llvm-project/clang/test/Analysis/unix-api.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/unix-api.c`
- `Purpose:` Validates `unix.API` checks for `open()` and `openat()`.
- `Key symbols/config:` Warns on excessive argument counts and non-integer mode arguments; accepts correct integer-mode cases.
- `Dependencies/integration:` Pure C API-shape checking over declared libc signatures.
- `Risks/study notes:` This file is about call-shape recognition, not resource modeling.
