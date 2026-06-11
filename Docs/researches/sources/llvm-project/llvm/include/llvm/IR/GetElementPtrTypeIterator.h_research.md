# Research: sources/llvm-project/llvm/include/llvm/IR/GetElementPtrTypeIterator.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/GetElementPtrTypeIterator.h`
Purpose: iterator utility for walking the sequence of types traversed by a GEP’s indices.

Important symbols/configuration: `generic_gep_type_iterator` stores operand position plus a `PointerUnion<StructType *, VectorType *, Type *>` describing either the current outer aggregate or current element type. `getIndexedType()` returns the type addressed by the current index; `isStruct`/`isVector`/`isSequential` and `getSequentialElementStride()` expose layout-relevant properties. Free helpers create iterators from `User`/`GEPOperator` or generic arrays of indices.

Dependencies/integration: depends on `DataLayout`, `DerivedTypes`, `Operator`, `User`, and `PointerUnion`. It is used by GEP analysis, folding, and offset computation logic.

Risks: the iterator’s semantics are nontrivial because the stored `CurTy` is sometimes an outer type and sometimes the current element type. The comments explicitly note this historical complexity and that `operator*()` is intentionally absent to avoid semantic confusion.

Study notes: arrays and top-level pointer stepping are treated as “flat sequential” indexing, while structs require outer-type knowledge for field lookup. Vector handling is separate because vector layout is packed differently from arrays.
