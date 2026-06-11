# Research: sources/llvm-project/clang/test/CodeGen/builtin_signbit.cpp

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin_signbit.cpp`
PowerPC endianness-sensitive test for `__builtin_signbit`, `signbitf`, and `signbitl` on `double` and `ppc_fp128 long double`. It inspects the raw integer bit patterns used to extract the sign bit, so its integration role is target-data-layout correctness, with the main risk being endian-specific lane selection for `ppc_fp128`.
