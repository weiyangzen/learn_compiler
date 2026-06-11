# Research: sources/llvm-project/clang/test/Preprocessor/has_include.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/has_include.c`
Purpose: very broad test of `__has_include` and `__has_include_next`: positive/negative cases, macro forms, misuse outside directives, malformed syntax, and line-spliced tokens. Important symbols/configuration: `MACRO1..MACRO7`, primary-source warnings for `__has_include_next`, many expected parser errors. Dependencies: header search plus builtin-query parser and conditional evaluation. Integration role: foundational feature-test API for header portability. Risks: large recovery surface; header-search semantics and warning policies are intertwined. Study notes: especially useful for seeing where macro expansion is and is not allowed around the builtin.
