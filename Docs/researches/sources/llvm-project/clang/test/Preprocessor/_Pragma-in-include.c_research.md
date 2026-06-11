# Research: sources/llvm-project/clang/test/Preprocessor/_Pragma-in-include.c

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/Preprocessor/_Pragma-in-include.c`
Purpose: crash/diagnostic preservation test for using `_Pragma` where an `#include` filename is expected. Integration role: validates the preprocessor reports both malformed `_Pragma` and malformed include rather than crashing. Risks/study notes: intentionally incomplete source stresses recovery.
