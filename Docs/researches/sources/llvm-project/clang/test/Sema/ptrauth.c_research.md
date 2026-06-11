# Research: sources/llvm-project/clang/test/Sema/ptrauth.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/ptrauth.c`
Main builtin semantic test for ptrauth intrinsics under `-fptrauth-intrinsics`. It covers builtin arity, valid key constants, pointer-vs-nonpointer operands, null-pointer warnings, result typing, and especially `__builtin_ptrauth_sign_constant` restrictions on globals/functions and discriminator forms. Integration role is builtin type checking plus target-specific key validation.
