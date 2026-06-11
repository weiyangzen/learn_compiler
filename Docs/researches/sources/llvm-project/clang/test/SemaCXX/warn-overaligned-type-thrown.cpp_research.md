# Research: sources/llvm-project/clang/test/SemaCXX/warn-overaligned-type-thrown.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-overaligned-type-thrown.cpp`
Purpose: ABI-sensitive exception test for warning on thrown overaligned types whose alignment exceeds runtime exception-object support. Important config is a large target matrix plus `UNDERALIGNED` / `NODIAG` modes; integration role is exception ABI knowledge in Sema, with direct binary-tooling relevance because supported throw-object alignment is target dependent.
