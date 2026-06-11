# Research: sources/llvm-project/clang/test/Sema/pragma-arc-cf-code-audited.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-arc-cf-code-audited.c`
- Purpose: tests pragma state machine for `#pragma clang arc_cf_code_audited`.
- Key symbols: malformed `foo` token, repeated `begin`/`end`, include of `Inputs/pragma-arc-cf-code-audited.h`.
- Integration/risk/study: this is about pragma nesting discipline across file boundaries; include-inside-pragma is explicitly forbidden.
