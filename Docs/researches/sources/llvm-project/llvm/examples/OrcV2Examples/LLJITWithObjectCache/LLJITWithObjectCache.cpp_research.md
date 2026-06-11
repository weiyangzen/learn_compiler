# Research: sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithObjectCache/LLJITWithObjectCache.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithObjectCache/LLJITWithObjectCache.cpp`
Defines `MyObjectCache : ObjectCache`, storing compiled objects in a `StringMap` keyed by `Module::getModuleIdentifier`, and injects it by overriding `setCompileFunctionCreator` to build a `TMOwningSimpleCompiler` with the cache. Integration is demonstrated by running the same JIT twice and seeing the second compilation hit cache; the visible risk is simplistic cache keying/in-memory storage, which is fine for the demo but not robust for content-based reuse.
