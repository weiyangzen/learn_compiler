# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/AbsoluteSymbols.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/AbsoluteSymbols.h`
Provides `AbsoluteSymbolsMaterializationUnit`, a `MaterializationUnit` specialization for pre-existing absolute addresses, plus the convenience factory `absoluteSymbols`. Dependencies are `MaterializationUnit.h` and ORC symbol container types; integration-wise this is the standard way to inject host/runtime addresses into a `JITDylib` without compilation or linking. The main behavior is immediate resolve/ready on materialization, so risks are mostly semantic: symbol flags must be correct up front, and there is no relocation-time validation beyond what `ExecutorSymbolDef` already carries.
