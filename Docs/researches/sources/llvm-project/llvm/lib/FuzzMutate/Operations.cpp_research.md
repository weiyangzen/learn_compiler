# Research: sources/llvm-project/llvm/lib/FuzzMutate/Operations.cpp

Source group: `group-006342-a98abfa2a7d5`
Grouped report: `Docs/researches/groups/group-006342-a98abfa2a7d5_research.md`

## `sources/llvm-project/llvm/lib/FuzzMutate/Operations.cpp`
- Purpose: defines the catalog of primitive fuzz operations and the operand predicates/builders for each.
- Important symbols:
  - `describeFuzzer*Ops` functions populate `std::vector<OpDescriptor>` by domain: integer, float, unary, control-flow, pointer, aggregate, vector, and “other”.
  - Descriptor constructors like `selectDescriptor`, `binOpDescriptor`, `cmpOpDescriptor`, `splitBlockDescriptor`, `gepDescriptor`, `extractValueDescriptor`, `insertValueDescriptor`, `extractElementDescriptor`, `insertElementDescriptor`, `shuffleVectorDescriptor`.
  - Helper predicates: `validExtractValueIndex`, `matchScalarInAggregate`, `validInsertValueIndex`, `validShuffleVectorIndex`.
- Dependencies: LLVM instruction builders, constants, function/basic-block IR APIs, and `OpDescriptor` predicate helpers from headers.
- Integration role: this is the declarative mutation vocabulary consumed by `InjectorIRStrategy::chooseOperation`; each descriptor couples operand constraints with a concrete builder lambda.
- Risks:
  - multiple TODOs mark known weakness areas: meaningless GEPs, multiple indices, undefined vector accesses, and inefficient constant/index plumbing;
  - `splitBlockDescriptor` mutates CFG and backedges and patches PHIs with poison, so downstream passes must tolerate very adversarial IR.
- Study notes:
  - the design is data-driven: descriptors are lightweight records of weight + operand predicates + builder function.
  - aggregate/vector index generation is deliberately conservative and often constant-backed, which keeps the mutator simpler but reduces structural diversity.
