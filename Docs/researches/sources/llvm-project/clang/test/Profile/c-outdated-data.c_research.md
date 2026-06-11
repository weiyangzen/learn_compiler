# Research: sources/llvm-project/clang/test/Profile/c-outdated-data.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-outdated-data.c`
Purpose: verifies diagnostics when profile data is partially mismatched or missing. Important symbols are `no_usable_data`, `no_data`, and `main`; the real payload is the two warning forms, with and without `-Wprofile-instr-missing`. Integration role: tests profile-reader reporting rather than codegen. Study note: it distinguishes “mismatched data ignored” from “no data”.
