# Research: sources/llvm-project/llvm/include/llvm/IR/GCStrategy.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/GCStrategy.h`
Purpose: describes garbage-collector-specific codegen strategy objects selected by a function’s `gc` attribute.

Important symbols/configuration: `GCStrategy` stores a registered strategy `Name` and booleans for `UseStatepoints`, `UseRS4GC`, `NeededSafePoints`, and `UsesMetadata`. Virtual `isGCManagedPointer()` allows a collector to classify pointer types under statepoints. `GCRegistry` is the plugin/registration mechanism, and `getGCStrategy()` looks up by name.

Dependencies/integration: ties into `GCModuleInfo`, collector metadata analysis, statepoint rewriting, and registry infrastructure. The strategy object is context-owned and meant to be immutable.

Risks: comments make clear the API straddles old `gc.root` and newer `gc.statepoint` paths, with current bias toward root-era options. Misconfigured combinations, especially `UseRS4GC` without `UseStatepoints`, are guarded by assertions.

Study notes: the key architectural role is declarative policy: collectors advertise what the pipeline should do, rather than each pass hardcoding collector names.
