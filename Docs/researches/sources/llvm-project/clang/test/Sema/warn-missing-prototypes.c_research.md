# Research: sources/llvm-project/clang/test/Sema/warn-missing-prototypes.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-missing-prototypes.c`
Tests `-Wmissing-prototypes` plus some `-Wdocumentation` interactions and parseable fix-its. It distinguishes proper prototypes from K&R-style/non-prototype declarations, local declarations that should not count, `extern` definitions, and insertion of `static` when a global definition lacks a prior prototype. Study notes: fix-it placement is stressed by qualifiers, comments, spacing, macros (`MY_CONST`), and zero-parameter functions that should become `void`.
