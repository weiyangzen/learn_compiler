# Research: sources/llvm-project/clang/include/clang/Basic/AArch64CodeGenUtils.h

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Basic/AArch64CodeGenUtils.h`
- Purpose: shared AArch64 codegen mapping tables from Clang builtin IDs to LLVM intrinsics, intended for both classic CodeGen and ClangIR.
- Important symbols/configuration: bitflag modifiers (`AddRetType`, `VectorizeArgTypes`, `UnsignedAlts`, `Use64BitVectors`, etc.), `ARMVectorIntrinsicInfo`, and two large inline tables `AArch64SIMDIntrinsicMap` and `AArch64SISDIntrinsicMap`; `NEONMAP0/1/2` macros compact table entries.
- Dependencies/integration: depends on `TargetBuiltins.h` and LLVM intrinsic enums for generic and AArch64-specific intrinsics; this is a central dispatch table for lowering Neon/crypto/bfloat/mfloat builtins. Risks/study notes: table correctness is highly ABI/codegen sensitive, especially alternate signed/unsigned intrinsic selection and type-modifier interpretation; comments admit the “SISD” table name is broader than its true contents.
