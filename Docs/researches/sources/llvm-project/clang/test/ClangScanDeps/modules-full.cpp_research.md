# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-full.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-full.cpp`
Large experimental-full JSON regression for implicit modules under both Clang and `clang-cl`. `header.h` optionally includes `header2.h`, so the test checks distinct hashes/PCM paths for `header1` with and without `INCLUDE_HEADER2`, suppression of implicit-module flags in generated commands, and stable TU deduplication across multiple compile commands.
