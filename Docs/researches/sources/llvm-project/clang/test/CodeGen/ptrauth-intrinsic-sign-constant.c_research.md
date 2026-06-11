# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-intrinsic-sign-constant.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-intrinsic-sign-constant.c`
Purpose: checks constant and runtime use of `__builtin_ptrauth_sign_constant`, including plain discriminator values and blended address discriminators. Important symbols are `external`, globals `ptr1`..`ptr5`, and `test_sign_constant_code`; dependency is ptrauth constant expression lowering. Integration role: covers one of the core front-end builtins used to form signed relocatable constants; risk is low but important for global initializer correctness.
