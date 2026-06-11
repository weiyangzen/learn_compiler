# Research: sources/llvm-project/clang/test/Preprocessor/stdc-ms-extension.cpp

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/stdc-ms-extension.cpp`
Purpose: checks `/Zc:__STDC__` handling in `clang_cl`. In C mode it should define `__STDC__`, while in C++ mode it should never do so and should diagnose the option as unused. Dependencies are `clang_cl`, `/TC`, and `/Zc:__STDC__`. Study note: this test captures an MSVC-driver policy difference, not generic frontend behavior.
