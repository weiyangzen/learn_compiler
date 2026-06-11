# Research: sources/llvm-project/llvm/include/llvm/PassRegistry.h

Source group: `group-006226-e05f9e594f56`
Grouped report: `Docs/researches/groups/group-006226-e05f9e594f56_research.md`

## `sources/llvm-project/llvm/include/llvm/PassRegistry.h`
Purpose: declares the global registry for legacy passes and listeners. Important symbols: `PassRegistry`, maps keyed by pass ID and pass argument, owned `PassInfo` storage, registration/listener APIs, and global `getPassRegistry()`. Dependencies: `DenseMap`, `StringMap`, RW mutex, `PassInfo`, listener forward declaration. Integration role: startup registration and pass-manager lookup both depend on this registry. Risks/study notes: the comment explicitly says the registry is not thread-safe semantically despite internal locking; clients needing parallel LLVM use are expected to isolate registries.
