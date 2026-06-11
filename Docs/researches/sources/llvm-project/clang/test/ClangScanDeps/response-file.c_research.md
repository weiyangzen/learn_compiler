# Research: sources/llvm-project/clang/test/ClangScanDeps/response-file.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/response-file.c`
Equivalent response-file regression for regular clang with `-verbatim-args`, ensuring expansion happens inside the scanner library rather than higher-level arg munging. The checked output confirms expansion of nested `@args_nested.txt`, normalized `-x c`, include path, and exact `file-deps` for `tu.c` and `include/header.h`.
