# Research: sources/llvm-project/clang/test/Preprocessor/include-directive2.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/include-directive2.c`
Purpose: tests angle/quoted include macro forms, extra-token warnings, empty filename rejection, and permissive trailing-empty-macro handling. Important symbols/configuration: `HEADER`, `EMPTY`, `FN limits.h>`, `#include <>`. Dependencies: include directive parser and macro expansion. Integration role: preserves standard include parsing quirks. Risks: directive lexing around macros is easy to regress. Study notes: comments call out PR3916 cases that should be accepted.
