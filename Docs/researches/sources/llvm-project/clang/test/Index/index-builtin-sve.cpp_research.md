# Research: sources/llvm-project/clang/test/Index/index-builtin-sve.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-builtin-sve.cpp`
Arm builtin-type USR coverage for `__SVInt8_t` and `__bf16`. It runs with `--target=aarch64 -target-feature +bf16 -target-feature +sve -std=c++11`, so the interesting dependency is feature-enabled builtin parsing. Integration is target-specific builtin symbol encoding.
