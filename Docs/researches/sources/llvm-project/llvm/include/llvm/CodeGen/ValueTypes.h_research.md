# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ValueTypes.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ValueTypes.h`
Purpose: defines `EVT`, the extended codegen value type abstraction that can represent both native `MVT`s and arbitrary LLVM IR types not natively enumerated. Important symbols/configuration: constructors and factories for integer/fp/vector forms, many size/category predicates, vector element/count transforms, string/debug printing, conversion to/from LLVM `Type`, and a large set of out-of-line helpers for extended types. Dependencies include `MachineValueType.h`, `TypeSize`, and LLVM IR types. Integration role: SelectionDAG-era type currency bridging low-level machine types and arbitrary IR-level types. Risks/study notes: scalable-vector handling is explicit and several APIs intentionally trap on misuse (`getVectorNumElements`); when studying type legalization, keep `EVT` versus `MVT` versus `LLT` roles separate because this header spans only the first two worlds.
