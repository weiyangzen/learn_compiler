# Research: sources/llvm-project/clang/test/SemaCXX/struct-class-redecl.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/struct-class-redecl.cpp`
Purpose: verifies `-Wmismatched-tags` diagnostics for redeclarations/definitions that alternate between `class`, `struct`, and `union`. Important symbols: `X`, templates `Y/G`, repeated `A`..`M` cases, pragma suppression block, and extensive embedded `FileCheck` expectations for note placement and “did you mean” text. Dependencies/integration: combines `-verify` with a second non-verify run piped to `FileCheck`; exercises warning suppression history, template tags, definitions vs declarations, and redefinition errors. Risks/study notes: high-maintenance diagnostic-format test; changing wording or note ordering will break many checks.
