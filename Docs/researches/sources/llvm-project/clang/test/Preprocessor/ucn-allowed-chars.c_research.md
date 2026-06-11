# Research: sources/llvm-project/clang/test/Preprocessor/ucn-allowed-chars.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/ucn-allowed-chars.c`
Purpose: validates which universal character names are permitted in identifiers across C99, C11, C23, C++03, and C++11. It distinguishes allowed continuation vs initial characters and hard-errors for control chars, surrogates, and banned ASCII-via-UCN cases like `\u0024`. Dependencies are standard mode and compatibility warnings. Study note: this is primarily a standards-conformance/diagnostics matrix, not a macro-expansion test.
