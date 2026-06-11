# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ValueTypes.td

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ValueTypes.td`
Purpose: TableGen source of truth for machine value-type definitions and metadata used to generate `MVT` tables/ranges. Important symbols/configuration: base classes (`ValueType`, `VTInt`, `VTFP`, `VTVec`, `VTScalableVec`, `VTVecTup`, `VTCheriCapability`, `PtrValueType`), the `ValueTypes` defset, normal scalar/vector/scalable/RISCV tuple/target-specific types, and pseudo/non-normal types like `iPTR`, `pAny`, `Any`, `cPTR`. Dependencies are purely TableGen metaprogramming. Integration role: feeds generated headers such as `GenVT.inc`, which in turn drive `MVT` classification, ranges, and sizes across the backend. Risks/study notes: adding or editing a value type here has wide generated fallout; the `isNormalValueType` split and pseudo-types are especially important because not every listed type belongs in runtime/simple-value-type ranges.
