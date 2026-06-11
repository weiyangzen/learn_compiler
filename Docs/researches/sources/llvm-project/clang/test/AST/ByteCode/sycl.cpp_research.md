# Research: sources/llvm-project/clang/test/AST/ByteCode/sycl.cpp

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/sycl.cpp`
- Purpose: very small SYCL-device compilation regression for `__builtin_sycl_unique_stable_name`. It only checks that a stable mangled type name for `decltype(a)` is produced under SPIR-V device mode.
- Important symbols are `constexpr int a`, `a_name`, and the `static_assert` comparing against `"_ZTSKi"`. Integration role is target-specific builtin constant folding; risk is name-mangling drift.
