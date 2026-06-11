# Research: sources/llvm-project/clang/test/Preprocessor/whitespace-ms-extensions.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/whitespace-ms-extensions.c`
Purpose: checks that `__pragma` in macro expansion stays textual without `-fms-extensions` but becomes a real `#pragma` line with a newline when MS extensions are enabled. Important symbol is macro `MACRO`, whose expansion shape is whitespace-sensitive. Integration role is Microsoft-compatibility preprocessing. Study note: newline preservation after synthetic pragmas is the key behavior under test.
