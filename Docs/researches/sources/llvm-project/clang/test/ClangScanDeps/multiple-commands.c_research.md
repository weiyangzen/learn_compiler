# Research: sources/llvm-project/clang/test/ClangScanDeps/multiple-commands.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/multiple-commands.c`
Exercises JSON output for a single compile command that expands into multiple driver jobs, such as `-no-integrated-cpp` and `-save-temps=obj`. Key configuration is `x86_64-apple-darwin`, explicit `commands` arrays, and rsp replay for module plus each TU phase; this file is central for tooling that consumes per-job rather than per-TU dependency commands.
