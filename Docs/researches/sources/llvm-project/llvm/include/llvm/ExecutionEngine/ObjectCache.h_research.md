# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/ObjectCache.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/ObjectCache.h`
Defines the abstract `ObjectCache` interface used by `ExecutionEngine`/ORC compilers to avoid recompiling modules when an object buffer is already available. The two essential hooks are `notifyObjectCompiled` and `getObject`; dependencies are just `Compiler.h`, `MemoryBuffer`, and `Module` forward declarations. Study note: this is deliberately narrow and module-keyed, so correctness depends entirely on the client’s cache key/versioning strategy, which is not encoded here.
