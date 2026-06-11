# Research: sources/llvm-project/clang/test/ClangScanDeps/regular_cdb.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/regular_cdb.cpp`
Baseline compile-database scan test without modules, validated under clang and clang-cl adapters and multiple thread counts/modes. The file only includes `header.h`, but check prefixes ensure each output target gets the right dependency set and that the scan does not accidentally generate `.d` files as a side effect.
