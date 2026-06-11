# Research: sources/llvm-project/clang/test/Preprocessor/macro_expandloc.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_expandloc.c`
Purpose: ensures diagnostics for macro-expanded `#include` filename errors point at the include directive, not the macro definition. Important symbols are `FOO` and `BAR`, each used in `#include FOO` / `#include BAR`. Integration role: checks diagnostic source-location attribution after macro expansion in directive context. Study note: this is a pure UX/diagnostic-location regression.
