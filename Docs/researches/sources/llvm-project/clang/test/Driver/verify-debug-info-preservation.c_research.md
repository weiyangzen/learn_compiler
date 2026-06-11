# Research: sources/llvm-project/clang/test/Driver/verify-debug-info-preservation.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/verify-debug-info-preservation.c`
Verifies that cc1 debug-info preservation testing flags pass through correctly when introduced via `-Xclang`, and that JSON export is warned/ignored in a normal compile where it has no effect. Important symbols are `-fverify-debuginfo-preserve` and `-fverify-debuginfo-preserve-export=`.
