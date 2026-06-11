# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sve-vectors-msvc.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sve-vectors-msvc.cpp`
Purpose: validates MSVC-style mangling for AArch64 SVE builtin types on Windows. The file covers raw scalable types and an aggregate tuple type (`__clang_svfloat64x4_t`) through template instantiation. Integration role is Windows ABI name generation rather than IR semantics; risk is cross-platform mangling parity bugs for Clang builtin vector types.
