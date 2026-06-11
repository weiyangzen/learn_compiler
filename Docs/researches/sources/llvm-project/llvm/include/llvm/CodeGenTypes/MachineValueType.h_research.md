# Research: sources/llvm-project/llvm/include/llvm/CodeGenTypes/MachineValueType.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGenTypes/MachineValueType.h`
Purpose: defines `MVT`, the enum-backed set of machine value types natively supported by at least one backend, generated from `ValueTypes.td`. Important symbols/configuration: `SimpleValueType` enum from `GenVT.inc`, dense classification predicates, vector element/count/size APIs, type constructors (`getFloatingPointVT`, `getIntegerVT`, `getVectorVT`, `getRISCVVectorTupleVT`), iteration helpers over VT ranges, and conversions from LLVM `Type`. Dependencies are generated VT metadata, `TypeSize`, and LLVM IR `Type`. Integration role: canonical SelectionDAG/simple-codegen value-type space that `EVT` wraps when a type is representable natively. Risks/study notes: many pseudo/overloaded types intentionally `llvm_unreachable` for size queries; this header is highly generated, so real semantics often trace back to `ValueTypes.td` and `GenVT.inc`.
