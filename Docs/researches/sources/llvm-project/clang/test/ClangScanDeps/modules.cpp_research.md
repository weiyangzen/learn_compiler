# Research: sources/llvm-project/clang/test/ClangScanDeps/modules.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules.cpp`
Classic multi-TU dependency scan test for modules in make-style output, run against both normal clang and clang-cl compilation databases and multiple thread counts/modes. It validates deterministic-enough dependency contents (`module.modulemap`, `header.h`, `header2.h`, optional Darwin `SDKSettings.json`) despite non-deterministic TU order.
