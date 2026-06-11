# Research: sources/llvm-project/clang/test/Sema/format-strings-signedness.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-signedness.c`
Purpose: validates signedness mismatch diagnostics for both `printf` and `scanf`, including enums and platform gating. Important symbols/config: multiple `RUN` lines test Linux and Win32 triples, `-Wformat-signedness` alone, suppression with `-Wno-format`, and `_WIN32` exclusions for enum underlying types; integration role is warning-group semantics plus type-check coverage; risk/study note: this file distinguishes signedness warnings from ordinary format warnings for GCC-compat behavior.
