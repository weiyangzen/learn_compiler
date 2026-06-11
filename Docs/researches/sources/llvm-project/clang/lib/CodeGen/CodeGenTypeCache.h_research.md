# Research: sources/llvm-project/clang/lib/CodeGen/CodeGenTypeCache.h

Source group: `group-004889-868484fc6cf3`
Grouped report: `Docs/researches/groups/group-004889-868484fc6cf3_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CodeGenTypeCache.h`
- Purpose: defines `CodeGenTypeCache`, a compact bundle of commonly reused LLVM scalar/pointer types, pointer-size/alignment facts, and runtime calling convention data.
- Important symbols/configuration: caches `VoidTy`, integer/floating scalar types, default/alloca/global/constant pointer types, `ProgramPtrTy`, and size/alignment bytes for `int`, pointers, and `size_t`. `RuntimeCC` exposes the runtime calling convention.
- Dependencies: minimal AST/Basic (`CharUnits`, address spaces) plus LLVM type and calling-convention declarations.
- Integration role: `CodeGenModule` inherits from this cache, so every `CodeGenFunction` can cheaply reuse canonical IR types and common target sizing without repeated queries or reconstruction.
- Risks: many fields are unions/byte-sized values; initialization order and exact interpretation matter. A stale or partially initialized cache would taint broad swaths of codegen because these types are foundational.
- Study notes: this file is structural, not algorithmic. Use it to decode later code that references `Int8PtrTy`, `GlobalsVoidPtrTy`, `PointerWidthInBits`, or `getRuntimeCC()` without recomputing where they come from.
