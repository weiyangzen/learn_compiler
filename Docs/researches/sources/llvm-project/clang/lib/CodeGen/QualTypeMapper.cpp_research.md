# Research: sources/llvm-project/clang/lib/CodeGen/QualTypeMapper.cpp

Source group: `group-004892-dbd101a5e4c7`
Grouped report: `Docs/researches/groups/group-004892-dbd101a5e4c7_research.md`

## `sources/llvm-project/clang/lib/CodeGen/QualTypeMapper.cpp`
- Purpose: lowers Clang `QualType` into `llvm::abi::Type` descriptions, preserving ABI-relevant size/alignment/layout information for downstream ABI reasoning rather than normal LLVM IR typing.
- Important symbols/configuration: `QualTypeMapper::convertType` canonicalizes and caches; `convertTypeImpl` dispatches by `Type::TypeClass`; specialized lowering exists for builtins, arrays, vectors, records, enums, complex, matrices, member pointers, and Objective-C object forms.
- Integration role: this is a type-description bridge between Clang AST and LLVM’s ABI type library (`llvm/ABI/Types.h`), useful for layout/calling-convention style reasoning outside direct IR emission.
- Dependencies: `ASTContext`, `TargetInfo`, `ASTRecordLayout`, C++ record metadata, `llvm::abi::TypeBuilder`, and `DataLayout`.
- Notable behavior: C++ record lowering includes base classes, virtual bases, field offsets, polymorphic/vtable presence, and flags like `CanPassInRegisters`. Many unsupported or premature type classes fail fast with `reportFatalInternalError`.
- Risks: a prominent TODO notes lost attributed-type alignment during canonicalization. Pointer alignment handling depends on target address-space APIs and explicitly distinguishes function pointers using program address space. Several declared helpers in the header are not implemented here (`convertMatrixType`, `getTypeSize`, `getPointerSize`, `getPointerAlign`), suggesting either dead declarations or incomplete integration.
- Study notes: this is not LLVM IR type lowering. Read it as “ABI schema synthesis.” The most important routines are `convertRecordType`, `convertCXXRecordType`, and `computeFieldInfo`, because they expose what layout information the ABI layer preserves.
