# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-pch-imports.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-imports.c`
Regression ensuring a module compiled with `-fmodule-name=C` does not inherit unrelated modular deps (`A`, `B`) from an included PCH. The key graph is `prefix.h -> B -> A`, TU textual `C.h`, and `D.h` importing `C`; scan output for module `C` must depend only on `E`, showing correct partitioning between PCH imports and active module build context.
