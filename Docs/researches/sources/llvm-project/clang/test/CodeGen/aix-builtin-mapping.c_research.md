# Research: sources/llvm-project/clang/test/CodeGen/aix-builtin-mapping.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/aix-builtin-mapping.c`
Purpose: ensures AIX `-mlong-double-64` mode maps certain `long double` builtins to 64-bit `double` LLVM intrinsics rather than IBM128 library semantics. Important symbols/config: `__builtin_modfl`, `__builtin_frexpl`, `__builtin_ldexpl`, and checks for `llvm.modf.f64`, `llvm.frexp.f64.i32`, `llvm.ldexp.f64.i32`; integration is builtin lowering conditioned on target long-double mode. Risks/study notes: the ABI mode switch is the key: wrong mapping would silently call the wrong precision/runtime family.
