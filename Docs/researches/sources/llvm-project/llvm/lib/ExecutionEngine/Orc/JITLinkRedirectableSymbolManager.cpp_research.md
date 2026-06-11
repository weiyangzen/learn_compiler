# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/JITLinkRedirectableSymbolManager.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/JITLinkRedirectableSymbolManager.cpp`
Builds redirectable symbols using JITLink rather than local stub managers by emitting a graph with one pointer cell and one jump stub per logical symbol. `emitRedirectableSymbols` creates `__orc_stub_ptrs` and `__orc_stubs` sections, synthesizes `Name$__stub_ptr` hidden pointer symbols plus callable public stubs, and claims the extra pointer symbols via `defineMaterializing`; `redirect` later looks up those pointer cells and patches them through `MemoryAccess::writePointers`. Integration role is a JITLink-native redirection backend for lazy reexports; study the stub naming convention and the reliance on constructor-injected pointer/stub creator functors.
