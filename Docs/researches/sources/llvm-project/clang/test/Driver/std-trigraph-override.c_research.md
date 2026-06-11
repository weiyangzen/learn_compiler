# Research: sources/llvm-project/clang/test/Driver/std-trigraph-override.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/std-trigraph-override.c`
Purpose: tests that an earlier trigraph-enabling C mode can be overridden by a later GNU mode while explicit `-trigraphs`/`-ftrigraphs` still wins. The source token `??(??)` is the actual probe, so preprocessing output is the observable behavior; integration role is language-standard precedence vs explicit lexer flags. Risk: only preprocess-level coverage, but standards/flag precedence is easy to regress.
