# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CompileOnDemandLayer.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CompileOnDemandLayer.h`
Declares `CompileOnDemandLayer`, an `IRLayer` that partitions modules for lazy per-function compilation using lazy call-through and indirect stubs. Important members are the `IndirectStubsManagerBuilder`, `emit`, `setImplMap`, nested `PerDylibResources`, and the `DylibResources` map guarded by `CODLayerMutex`; dependencies include a large slice of IR APIs, `IndirectionUtils`, `LazyReexports`, speculation/runtime-dyld support, and value-mapping utilities. Integration role is classic ORC lazy compilation, with risks around alias/implementation map correctness, per-dylib resource lifetime, and the inherent complexity of transforming modules while preserving symbol/linkage semantics.
