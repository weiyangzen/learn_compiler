# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenTypeCache.h

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenTypeCache.h`
- Purpose: defines `CIRGenTypeCache`, a bundle of frequently used primitive CIR/MLIR types and size/alignment facts copied into `CIRGenFunction`.
- Important symbols:
  - Cached scalar types: signed/unsigned ints, float formats, `voidTy`, `uCharTy`.
  - Pointer-related entries: `voidPtrTy`, `uInt8PtrTy`, `allocaInt8PtrTy`, generic pointer/size alignments, `cirAllocaAddressSpace`.
  - Utility accessors return `CharUnits` for size/align and expose the alloca address space.
- Dependencies: CIR types, MLIR ptr memory-space interface, Clang `CharUnits` and address-space enums.
- Integration role: avoids repeated recomputation/querying of target- and dialect-specific primitive type objects during codegen.
- Risks:
  - Uses unions for aliasing `uIntPtrTy`/`sizeTy` and pointer size/alignment fields; initialization discipline matters.
- Study notes: this is state-only infrastructure. The interesting behavior lives in whoever populates the cache, not in this header.
