# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/CompileOnDemandLayer.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/CompileOnDemandLayer.cpp`
- Purpose: Implements lazy IR compilation by splitting symbols into callable and non-callable sets, compiling the real module into a hidden implementation `JITDylib`, and exposing reexports/stubs from the target `JITDylib`.
- Important symbols/configuration: `CompileOnDemandLayer::emit` partitions `R->getSymbols()` by `Flags.isCallable()`; non-callables become plain `reexports`, callables become `lazyReexports` via `LazyCallThroughManager` and an `IndirectStubsManager`; `setImplMap` installs an optional aliasee-implementation map for stub generation.
- Dependencies: Uses `IRLayer`, `BasicIRLayerMaterializationUnit`, `lazyReexports`, `reexports`, `LazyCallThroughManager`, and `IndirectStubsManagerBuilder`.
- Integration role: This layer sits above a concrete IR-emitting base layer and rewrites symbol exposure so functions compile on first call instead of eagerly.
- Risks: `getPerDylibResources` mutates both target and implementation link orders and assumes the target is first in its own search order with `MatchAllSymbols`; wrong link-order state would break lazy lookup or visibility.
- Study notes: The core mental model is “public stub dylib + private impl dylib.” Follow `getPerDylibResources` to understand why symbol resolution still finds the compiled definitions.
