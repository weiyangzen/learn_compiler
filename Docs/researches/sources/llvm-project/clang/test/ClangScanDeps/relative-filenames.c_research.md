# Research: sources/llvm-project/clang/test/ClangScanDeps/relative-filenames.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/relative-filenames.c`
Verifies that compilation-database entries with relative `file` and relative command arguments are resolved against each entry’s `directory`. Two separate directories each include a distinct `head.h`; the test is important for consumers of `-format make`, where wrong cwd handling silently cross-wires dependencies.
