# Research: sources/llvm-project/clang/test/Preprocessor/warn-macro-unused.h

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/warn-macro-unused.h`
Purpose: provides `unused_from_header` for the unused-macro test. Its role is purely as included input to verify that later `#undef` of a header macro does not trigger a warning. No standalone risks beyond coupling to the parent test.
