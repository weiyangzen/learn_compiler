# Research: sources/llvm-project/llvm/include/llvm/FuzzMutate/Operations.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/Operations.h`
- Purpose: declarations for stock `OpDescriptor` builders and grouped descriptor-population routines.
- Important symbols: category populators like `describeFuzzerIntOps`, `describeFuzzerFloatOps`, `describeFuzzerControlFlowOps`, `describeFuzzerPointerOps`, `describeFuzzerAggregateOps`, `describeFuzzerVectorOps`, `describeFuzzerUnaryOperations`, `describeFuzzerOtherOps`; per-op factories like `binOpDescriptor`, `cmpOpDescriptor`, `gepDescriptor`, `shuffleVectorDescriptor`.
- Dependencies: layered directly on `OpDescriptor.h` plus LLVM instruction enums/types.
- Integration role: supplies the default operation catalog used by mutators such as `InjectorIRStrategy::getDefaultOps()`.
- Risks: descriptor correctness is critical because the rest of the mutator assumes builders and operand predicates are aligned; the API exposes weights at descriptor-construction time, so bad defaults can distort fuzz coverage.
- Study notes: this file is an index of mutation primitives rather than logic. Cross-reference with `OpDescriptor` for operand semantics and with `IRMutator` for strategy consumption.
