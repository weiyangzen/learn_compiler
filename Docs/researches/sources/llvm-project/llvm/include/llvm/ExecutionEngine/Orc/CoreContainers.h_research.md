# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CoreContainers.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CoreContainers.h`
Defines the foundational ORC container aliases: `SymbolNameSet`, `SymbolNameVector`, `SymbolMap`, `SymbolFlagsMap`, and `SymbolDependenceMap`. Dependencies are dense containers, `JITSymbol.h`, `ExecutorSymbolDef.h`, and `SymbolStringPool.h`; integration-wise this header standardizes symbol-keyed data structures across ORC core and plugins. Study note: all containers are keyed by interned `SymbolStringPtr`, so pointer identity and pool lifetime are assumed throughout the subsystem.
