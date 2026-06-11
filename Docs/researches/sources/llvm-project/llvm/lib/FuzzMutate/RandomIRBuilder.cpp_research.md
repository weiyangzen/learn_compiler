# Research: sources/llvm-project/llvm/lib/FuzzMutate/RandomIRBuilder.cpp

Source group: `group-006342-a98abfa2a7d5`
Grouped report: `Docs/researches/groups/group-006342-a98abfa2a7d5_research.md`

## `sources/llvm-project/llvm/lib/FuzzMutate/RandomIRBuilder.cpp`
- Purpose: randomized IR construction helper that finds or creates legal sources/sinks, globals, allocas, loads/stores, and synthetic functions/types for mutations.
- Important symbols:
  - dominator helpers: `getDomTree`, `getDominators`, `getDominatees`.
  - storage/source creation: `createStackMemory`, `findOrCreateGlobalVariable`, `findOrCreateSource`, `newSource`, `findPointer`.
  - target-specific memory helpers: `buildTargetLegalPtr`, `buildTargetLegalStore`, `buildTargetLegalLoad`; currently special-case AMDGCN address-space 8 -> 7 casts.
  - sink wiring: `isCompatibleReplacement`, `connectToSink`, `newSink`.
  - random factories: `randomType`, `createFunctionDeclaration`, `createFunctionDefinition`.
- Dependencies: LLVM dominator tree analysis, `DataLayout`, IR instruction builders, module/function APIs, and local `Random`/`OpDescriptor` abstractions.
- Integration role: this is the mutation substrate behind nearly every strategy in `IRMutator.cpp`; it encapsulates “find something type-compatible and place it somewhere verifier-legal enough.”
- Risks:
  - many operations insert temporary IR and then roll it back if predicates fail; bugs here would leave dangling/invalid instructions;
  - target legality handling is minimal and explicitly architecture-specific, so other backends may still see invalid memory patterns;
  - `llvm_unreachable` is used when no source/sink path succeeds, so invariant mistakes become hard crashes.
- Study notes:
  - source/sink kind order is randomized each call, which increases corpus diversity without changing high-level strategies.
  - `isCompatibleReplacement` is a key safety gate; it blocks operand rewrites for indices, immargs, indirect calls, and other sensitive positions.
  - synthetic function definitions return uninitialized loaded allocas for non-void returns, intentionally maximizing weird-but-typed IR.
