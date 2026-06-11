# Research: sources/llvm-project/llvm/include/llvm/ABI/Types.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm/ABI/Types.h`
- Purpose: defines the ABI library’s own type system, mirroring ABI-relevant frontend type properties independently of LLVM IR types.
- Important symbols/config: `TypeKind`; base `Type` with size/alignment helpers; concrete `VoidType`, `ComplexType`, `IntegerType`, `FloatType`, `PointerType`, `MemberPointerType`, `ArrayType`, `VectorType`, `RecordType`; `FieldInfo`, `StructPacking`, `RecordFlags`; `TypeBuilder` using `BumpPtrAllocator`.
- Dependencies/integration: depends on LLVM ADT/support utilities like `APFloat`, `ArrayRef`, `BitmaskEnum`, `Alignment`, `Allocator`, `TypeSize`; this is the core model consumed by `FunctionInfo`, `TargetInfo`, and `IRTypeMapper`.
- Risks/study notes: many methods assume fixed-size semantics in places (`isZeroSize`, some `getFixedValue` use), so scalable-size handling deserves attention when reading implementations. `TypeBuilder` owns type lifetime through bump allocation, which fits cache/pointer-identity usage elsewhere but makes objects arena-bound.
