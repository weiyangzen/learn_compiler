# Research: sources/llvm-project/clang/unittests/libclang/TestUtils.h

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/unittests/libclang/TestUtils.h`
Purpose: shared gtest fixture and helpers for libclang tests, creating disposable temp directories, indexes, translation units, and unsaved-file mappings.
Important symbols: `LibclangParseTest` owns `CXIndex`, `CXTranslationUnit`, `TUFlags`, `UnsavedFiles`, and teardown cleanup; `WriteFile`, `MapUnsavedFile`, `Traverse`, and `fromCXString` are the central utilities.
Dependencies/integration: wraps LLVM filesystem/path APIs and libclang C cursors/visitation APIs into a reusable test harness used by both normal and crash tests.
Risks/study notes: `MapUnsavedFile` preserves stable backing storage via `unique_ptr<string>` so `CXUnsavedFile` pointers remain valid; teardown ordering uses `std::greater<>` to remove children before parents, which is a subtle but intentional filesystem invariant.
