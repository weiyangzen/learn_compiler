# Research: sources/llvm-project/clang/test/SemaCXX/thread-safety-annotations.h

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/thread-safety-annotations.h`
Purpose: support header abstracting two spellings of Clang thread-safety attributes. Important symbols: `USE_CAPABILITY` switch and macros like `LOCKABLE`, `EXCLUSIVE_LOCK_FUNCTION`, `UNLOCK_FUNCTION`, `GUARDED_BY`, `SCOPED_LOCKABLE`, `NO_THREAD_SAFETY_ANALYSIS`. Dependencies/integration: consumed by multiple thread-safety tests to run both capability-style and legacy lockable-style attributes. Risks/study notes: this header is configuration glue; changing a macro name or attribute mapping affects a broad test surface.
