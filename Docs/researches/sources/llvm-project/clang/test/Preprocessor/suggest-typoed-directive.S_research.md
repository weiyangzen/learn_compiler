# Research: sources/llvm-project/clang/test/Preprocessor/suggest-typoed-directive.S

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/suggest-typoed-directive.S`
Purpose: verifies that assembler preprocessing mode does not diagnose typo-like directives inside inactive blocks. It uses intentionally misspelled directives under `#ifdef UNDEFINED` and expects no diagnostics. Integration role is suppressing over-eager typo suggestions in assembly/preprocessor contexts. Risk is false-positive diagnostics if skipped-block logic or assembly-mode heuristics change.
