# Research: sources/llvm-project/clang/test/Tooling/clang-check-analyze-save-temps.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-analyze-save-temps.cpp`
Purpose: ensures `clang-check -analyze` strips/neutralizes output-generation options like `-save-temps` and redundant `-fsyntax-only` so analyzer execution still happens. The null dereference produces an expected analyzer warning. Risks/study: tooling must sanitize frontend-driver flags before analyzer invocation.
