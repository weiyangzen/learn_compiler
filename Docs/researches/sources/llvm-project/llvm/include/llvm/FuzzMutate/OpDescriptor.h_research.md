# Research: sources/llvm-project/llvm/include/llvm/FuzzMutate/OpDescriptor.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/OpDescriptor.h`
- Purpose: declarative description layer for IR operations that the mutator can synthesize.
- Important symbols: `makeConstantsWithType`, `SourcePred`, `OpDescriptor`, and many inline predicate factories such as `onlyType`, `anyType`, `anyIntType`, `anyPtrType`, `matchFirstType`, `matchSecondType`, `matchFirstLengthWAnyType`, `anyAggregateType`, `anyVectorType`.
- Dependencies: LLVM IR type/value hierarchy, constants, vectors, poison values, and `report_fatal_error`.
- Integration role: `SourcePred` is the core operand-selection abstraction. An `OpDescriptor` combines weighted operand predicates with a `BuilderFunc` that emits the actual instruction/value.
- Risks: default constant generation for `SourcePred(Pred, std::nullopt)` can `report_fatal_error` if no base type matches; pointer constant generation currently uses poison pointers and has TODOs about realism/opaque pointers; predicate assertions assume callers respect operand ordering.
- Study notes: this header is more about operand search space than instruction building. The `Cur` operand list represents partially-built operations, so many predicates are intentionally stateful across operand positions.
