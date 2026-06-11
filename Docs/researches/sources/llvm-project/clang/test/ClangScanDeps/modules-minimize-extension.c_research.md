# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-minimize-extension.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-minimize-extension.c`
Checks that dependency-directive minimization still runs on atypical source/header extensions like `header.pch`. The critical dependency is `header.pch` including `b.h` and referencing `B`; if minimization skipped the `.pch` file, scan/build would fail semantically, so this guards extension-sensitive scanner paths.
