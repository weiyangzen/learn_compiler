# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EPCGenericDylibManager.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EPCGenericDylibManager.cpp`
Implements a generic executor-process-backed `DylibManager` using bootstrap wrapper symbols exposed by the executor runtime. The visible special logic is SPS serialization for `SymbolLookupSet` elements (`SPSRemoteSymbolLookupSetElement`) so remote lookups preserve the “required symbol” bit; operationally, `CreateWithDefaultBootstrapSymbols` captures wrapper addresses, `open` calls the remote `dlopen` wrapper, and both `lookupAsync` overloads forward to the same async resolve wrapper. Its integration role is low-level EPC transport for higher-level generators like `EPCDynamicLibrarySearchGenerator`; main study points are the serialized ABI contract and the dual `SymbolLookupSet` / `RemoteSymbolLookupSet` entry points.
