# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-symlink.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-symlink.c`
PCH/module scan regression where a module header is reached through a symlink (`symlink.h -> original.h`) and later the TU includes the original directly. The meaningful dependencies are the PCH build of module `mod` plus TU macro usage from `original.h`; the test is aimed at path consistency during validation/minimization with symlinked headers.
