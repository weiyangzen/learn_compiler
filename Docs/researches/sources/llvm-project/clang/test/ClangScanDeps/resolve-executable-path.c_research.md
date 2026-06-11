# Research: sources/llvm-project/clang/test/ClangScanDeps/resolve-executable-path.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/resolve-executable-path.c`
Checks that a bare compiler name found via `PATH` is expanded to an absolute executable path in scan output, both from a compilation database and a literal command line. The synthetic symlinked tool `x86_64-w64-mingw32-clang` and single `source.c` make this a driver-path resolution regression.
