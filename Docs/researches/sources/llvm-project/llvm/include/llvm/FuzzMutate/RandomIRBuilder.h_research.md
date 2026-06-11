# Research: sources/llvm-project/llvm/include/llvm/FuzzMutate/RandomIRBuilder.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/RandomIRBuilder.h`
- Purpose: stateful helper for constructing or finding random IR values, sinks, globals, and functions during mutation.
- Important symbols: `RandomEngine` alias (`std::mt19937`), `RandomIRBuilder` fields `Rand`, `KnownTypes`, `MinArgNum`, `MaxArgNum`, `MinFunctionNum`; source/sink enums; APIs like `createStackMemory`, `findOrCreateGlobalVariable`, `findOrCreateSource`, `newSource`, `connectToSink`, `newSink`, `findPointer`, `randomType`, `createFunctionDeclaration/Definition`.
- Dependencies: forward-declared IR classes and `fuzzerop::SourcePred`; uses `ArrayRef`, `SmallVector`, `<random>`.
- Integration role: execution engine underneath higher-level mutation strategies. It encapsulates how mutations discover existing IR anchors versus synthesizing new ones.
- Risks: many operations are probabilistic and may create new globals/allocas/functions as side effects; source/sink selection policy is encoded by enums and hidden implementation, so mutation reproducibility depends heavily on this class; `KnownTypes` limits what constants/types can be created.
- Study notes: this is the main “construction toolbox” for strategies. Separate “source” and “sink” APIs mirror dataflow growth in either direction.
