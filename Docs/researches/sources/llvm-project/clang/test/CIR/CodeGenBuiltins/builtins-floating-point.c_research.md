# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtins-floating-point.c

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtins-floating-point.c`
Purpose: exhaustive CIR/LLVM builtin-lowering test for scalar floating-point math, rounding, and conversion builtins across `float`/`double`/`long double`, comparing CIR (`cir.*` ops), CIR-emitted LLVM, and classic codegen (`OGCG`). Important symbols are the paired `my_*` builtin wrappers and `call_*` libc-name wrappers, plus target-sensitive checks for `!cir.long_double<!cir.f80>` vs `!cir.long_double<!cir.double>` on AArch64 and special cases like `__builtin_flt_rounds`/`__builtin_set_flt_rounds`; dependencies are `%clang_cc1`, `FileCheck`, LLVM math intrinsics, and target ABI long-double layout. Integration role: this is a large conformance matrix for CIR builtin recognition and libc-call canonicalization; risk/study note: because it is highly repetitive, missing one family/type/target combination or changing intrinsic names/flags like `nsz` on `fmax/fmin` can silently regress only a narrow slice.
