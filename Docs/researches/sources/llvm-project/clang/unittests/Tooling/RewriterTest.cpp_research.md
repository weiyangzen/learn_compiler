# Research: sources/llvm-project/clang/unittests/Tooling/RewriterTest.cpp

Source group: `group-006130-ce1a87466666`
Grouped report: `Docs/researches/groups/group-006130-ce1a87466666_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RewriterTest.cpp`
- Purpose: focused checks for `Rewriter` persistence and a merge edge case using replacements.
- Important symbols/configuration: `RewriterTestContext` fixture; `overwriteChangedFiles()` is expected to return `false` on full success and `true` if some changed files fail to flush while others still proceed; `AdjacentInsertAndDelete` uses `Replacements::merge()` plus `applyAllReplacements()`.
- Dependencies: `RewriterTestContext.h`, `clang/Tooling/Core/Replacement.h`, gtest.
- Integration role: validates disk-write behavior and confirms adjacent delete/insert composition produces the intended final text.
- Risks: return-value polarity of `overwriteChangedFiles()` is easy to misread; tests depend on temp-file creation and filesystem behavior.
- Study notes: pair this with `FlushRewrittenFilesTest` in `RefactoringTest.cpp`; together they define practical expectations for rewrite flushing.
