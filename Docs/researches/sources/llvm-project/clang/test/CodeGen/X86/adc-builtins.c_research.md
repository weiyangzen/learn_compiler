# Research: sources/llvm-project/clang/test/CodeGen/X86/adc-builtins.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/adc-builtins.c`
- Purpose/config: Tests `_addcarry_u32/_u64` and `_subborrow_u32/_u64` intrinsics from `<x86intrin.h>` in both C and C++. It expects lowering to `llvm.x86.addcarry.{32,64}` and `llvm.x86.subborrow.{32,64}` and checks extraction of carry/result components.
- Integration/risks/study notes: The C++ half also validates constexpr folding via `Result<T>` and many `static_assert`s, so this file covers both IR emission and constant evaluation semantics. Good reference for multi-result x86 intrinsic wrappers returning carry while storing arithmetic output through a pointer.
