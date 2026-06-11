# Research: sources/llvm-project/clang/test/Sema/overflow-behavior-assignment-pedantic.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/overflow-behavior-assignment-pedantic.c`
- Purpose: tests experimental overflow-behavior-qualified integer types and a pedantic assignment warning when behavior metadata is discarded.
- Key symbols/config: `__ob_wrap`, `__ob_trap`, `-fexperimental-overflow-behavior-types`, warning group `-Wimplicit-overflow-behavior-conversion-assignment-pedantic`.
- Integration/risk/study: narrow policy test: only wrap-to-plain unsigned assignment warns here.
