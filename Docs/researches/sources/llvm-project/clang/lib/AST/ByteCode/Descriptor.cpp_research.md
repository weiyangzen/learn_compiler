# Research: sources/llvm-project/clang/lib/AST/ByteCode/Descriptor.cpp

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Descriptor.cpp`
Purpose: Implements `Descriptor`, the metadata object describing VM allocations, storage layout, nested fields/elements, and ctor/dtor behavior.

Important symbols/configuration: Helper families `ctorTy`/`dtorTy`, `ctorArrayTy`/`dtorArrayTy`, `ctorArrayDesc`/`dtorArrayDesc`, `ctorRecord`/`dtorRecord`, and `initField`/`initBase` populate inline descriptors and recursively initialize composite storage. Constructors cover primitives, primitive arrays, unknown-size arrays, composite arrays, records, and dummy descriptors. `needsRecordDtor`, `getType`, `getElemQualType`, `getDataType`, `hasTrivialDtor`, and `getElemDataSize` encode layout/type introspection.

Dependencies: Uses `Record`, `InlineDescriptor`, `InitMapPtr`, primitive wrappers (`Boolean`, `Floating`, `IntegralAP`, `Pointer`, `MemberPointer`, `FixedPoint`), and Clang AST nodes for source/type recovery.

Integration role: Every `Block` allocation is parameterized by a `Descriptor`; allocators, pointer logic, destruction, and diagnostics all consume these layout rules.

Risks: Layout logic is dense and depends on exact offset conventions, including inline descriptor placement immediately before nested objects. Union/base/virtual-base initialization semantics are subtle; mistakes here would corrupt lifetime or mutability tracking globally.

Study notes: Start with primitive vs primitive-array vs record constructors, then read `initField`/`initBase` to understand how per-field flags like `IsActive`, `IsConstInMutable`, and `LifeState` are seeded.
