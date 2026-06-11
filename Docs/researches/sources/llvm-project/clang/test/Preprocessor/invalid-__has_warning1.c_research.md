# Research: sources/llvm-project/clang/test/Preprocessor/invalid-__has_warning1.c

Source group: `group-006026-0ed4b7b61728`
Grouped report: `Docs/researches/groups/group-006026-0ed4b7b61728_research.md`

## `sources/llvm-project/clang/test/Preprocessor/invalid-__has_warning1.c`
- Purpose: negative parser test for unterminated `__has_warning(`.
- Important configuration: `%clang_cc1 -verify %s`; the last-line placement is intentional so EOF diagnostics land on the builtin invocation.
- Integration role / risks / study notes: validates preprocessor expression error recovery and diagnostic text/counts (`unterminated`, `expected`); fragile mainly to wording/count changes in diagnostics.
