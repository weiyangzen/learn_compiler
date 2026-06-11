# Research: sources/llvm-project/clang/test/Preprocessor/warn-macro-undef-true.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/warn-macro-undef-true.c`
Purpose: checks `-Wundef-true` behavior around `true` before C23, after explicit definition, after `#undef`, and when `true` expands to itself. It also proves `#pragma clang diagnostic warning "-Wundef"` can override the specialized warning mode. Integration role is standard-version-sensitive PP diagnostics. Risk is subtle because C23 changes the language expectation.
