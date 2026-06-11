# Research: sources/llvm-project/clang/unittests/AST/SizelessTypesTest.cpp

Source group: `group-006106-8eb2ac0a0f3c`
Grouped report: `Docs/researches/groups/group-006106-8eb2ac0a0f3c_research.md`

## `sources/llvm-project/clang/unittests/AST/SizelessTypesTest.cpp`
- Purpose: validates `Type` classification APIs for sizeless and sizeless-builtin types, using AArch64 SVE builtins as the concrete corpus.
- Important symbols: `SizelessTypeTester` fixture builds an AST for `struct foo;`, then compares `Ctx.Sve*` builtin types, `VoidTy`, `PseudoObjectTy`, `FooTy`, and pointer/reference wrappers.
- Dependencies/config: target forced to `aarch64-linux-gnu`; uses `ASTUnit`, `ASTContext`, and direct type predicates `isSizelessBuiltinType()` / `isSizelessType()`.
- Integration/risk/study notes: confirms that raw SVE types are sizeless but pointers/references to them are not; coverage is target-specific and does not exercise non-SVE sizeless categories.
