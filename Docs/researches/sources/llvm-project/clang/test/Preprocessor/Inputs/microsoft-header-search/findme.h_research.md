# Research: sources/llvm-project/clang/test/Preprocessor/Inputs/microsoft-header-search/findme.h

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/Preprocessor/Inputs/microsoft-header-search/findme.h`
Purpose: intentionally wrong top-level `findme.h` that errors if chosen. Integration role: negative control proving the Microsoft search algorithm did not stop at an incorrect earlier candidate. Risks/study notes: very useful for catching regressions in include lookup precedence.
