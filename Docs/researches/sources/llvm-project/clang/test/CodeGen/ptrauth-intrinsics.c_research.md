# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-intrinsics.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-intrinsics.c`
Purpose: verifies direct lowering of ptrauth builtins to LLVM intrinsics: `auth`, `strip`, `sign_unauthenticated`, `auth_and_resign`, `auth_load_relative_and_sign`, `blend_discriminator`, `sign_generic_data`, and `string_discriminator`. Important symbols are globals `fnptr`, `int_discriminator`, `ptr_discriminator`, `signature`, and `test_*` functions; dependencies are ptrauth intrinsic support and target availability. Integration role: foundational builtin-to-intrinsic mapping test; risk is mainly intrinsic signature churn.
