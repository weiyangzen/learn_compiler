# Research: sources/llvm-project/clang/test/Analysis/free.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/free.c`
- Purpose: C invalid-`free` diagnostics suite for `unix.Malloc`.
- Important symbols: freeing locals, statics, constants, labels, functions, `alloca`, blocks, globals, parameters, and unknown pointer expressions.
- Integration/risk notes: checks both high-level user warnings and lower-level non-heap-object wording; dual RUN lines ensure behavior is stable under optimistic dynamic memory modeling.
