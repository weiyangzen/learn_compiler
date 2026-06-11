# Research: sources/llvm-project/clang/test/SemaCXX/thread-safety-reference-handling.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/thread-safety-reference-handling.cpp`
Purpose: regression that thread-safety analysis handles references bound to temporaries with virtual destructors cleanly. Important symbols: polymorphic `Base`, derived `S`, and `const S &s = S();`. Dependencies/integration: `-Wthread-safety-analysis` with no expected diagnostics. Risks/study notes: tiny lifetime/reference-handling robustness test.
