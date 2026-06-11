# Research: sources/llvm-project/clang/include/clang/AST/APValue.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/APValue.h`
- Purpose: defines `APValue`, Clang’s discriminated union for constant-evaluation results: integers, floats, fixed-point, complex values, lvalues, vectors, matrices, arrays, structs, unions, member pointers, and address-label diffs.
- Important symbols: `APValue::ValueKind`, `APValue::LValueBase`, `LValuePathEntry`, `TypeInfoLValue`, `DynamicAllocLValue`, `ASTConstraintSatisfaction`-style trailing storage is not here; this file instead uses manual placement-new over `AlignedCharArrayUnion`.
- Dependencies: LLVM `APFloat`, `APSInt`, `APFixedPoint`, `FoldingSet`, `PointerUnion`, `PointerIntPair`; many AST forward decls (`Expr`, `FieldDecl`, `ValueDecl`, `Type`, `QualType`, `CharUnits`).
- Integration role: central value container for constexpr evaluation, template argument objects, serialization/import, diagnostics/dumping, and folding-set profiling.
- Memory/lifetime model: non-trivial manual union management. `Kind` drives accessors, `DestroyDataAndMakeUninit()` tears down active members, and vector/matrix/array/struct payloads own `new[]`-allocated `APValue` arrays.
- Visible risks:
  - correctness depends on strict `Kind` discipline; most accessors are `assert`-guarded only.
  - copy/move/destructor paths are complex because payload members range from trivial scalars to heap-owned arrays and opaque lvalue path state.
  - `LValueBase`/`DynamicAllocLValue` depend on low-bit pointer packing assumptions (`NumLowBitsAvailable = 3`).
- Study notes: this header is best read in layers: scalar kinds first, then lvalue representation (`Base + Offset + Path`), then aggregate storage structs (`Vec`, `Mat`, `Arr`, `StructData`, `UnionData`), then builder/accessor APIs.
