# Research: sources/llvm-project/clang/test/CodeGen/asan-globals-gc.cpp

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-globals-gc.cpp`
Purpose: checks when ASan global registration calls are omitted under `-fsanitize-address-globals-dead-stripping`. Important configuration is the cross-product of `-fsanitize-address-globals-dead-stripping`, `-fdata-sections`, and `-fno-integrated-as` on Linux/Windows/macOS; symbol is just `global`. Integration role is ASan globals GC/comdat strategy; risk is emitting registration when dead-stripping mode expects section-based discovery instead.
