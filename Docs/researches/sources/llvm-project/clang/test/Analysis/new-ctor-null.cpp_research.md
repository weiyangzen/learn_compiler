# Research: sources/llvm-project/clang/test/Analysis/new-ctor-null.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new-ctor-null.cpp`
Purpose: checks the non-throwing `throw()` `operator new/new[]` returning null and how constructor execution is still modeled. Important symbols are `clang_analyzer_warnIfReached` inside `S()` and global invalidation after `new S()`; integration role is current analyzer behavior around null-returning nothrow allocation. Risks/study notes: both highlighted `FIXME`s are important: constructors are still entered with null `this`, and global invalidation is too aggressive.
