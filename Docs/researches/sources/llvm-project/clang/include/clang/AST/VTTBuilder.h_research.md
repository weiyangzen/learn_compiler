# Research: sources/llvm-project/clang/include/clang/AST/VTTBuilder.h

Source group: `group-004776-e6b49aed1020`
Grouped report: `Docs/researches/groups/group-004776-e6b49aed1020_research.md`

## `sources/llvm-project/clang/include/clang/AST/VTTBuilder.h`
Purpose: declares the builder for VTT layouts used by C++ ABI support for construction/destruction of classes with virtual bases.

Important symbols/configuration:
- `VTTVTable` identifies a base subobject and whether it is virtual.
- `VTTComponent` stores a VTT entry as `(VTableIndex, BaseSubobject)`.
- `VTTBuilder` accumulates `VTTVTables`, `VTTComponents`, `SubVTTIndices`, and `SecondaryVirtualPointerIndices`.
- Internal layout helpers include `LayoutVTT`, `LayoutSecondaryVTTs`, `LayoutSecondaryVirtualPointers`, and `LayoutVirtualVTTs`.

Dependencies/integration:
- Depends on `BaseSubobject`, `CharUnits`, `ASTRecordLayout`, `CXXRecordDecl`, and LLVM dense/small containers.
- This is ABI-lowering infrastructure consumed by later codegen/vtable-emission logic.

Risks:
- Correctness depends on subtle ABI rules around morally virtual bases, secondary VTTs, and construction order.
- Dense maps keyed by `BaseSubobject` imply stable structural identity and correct hashing/equality elsewhere.

Study notes:
- This header is declarative; the real algorithm lives in the implementation file.
- Understand it together with `VTableBuilder.h`, since VTTs are auxiliary structures around construction vtables.
