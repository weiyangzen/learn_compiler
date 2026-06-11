# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/ExecutorResolver.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/ExecutorResolver.cpp`
Purpose: executor-side resolver that looks up symbols inside a loaded dylib handle. `DylibSymbolResolver::resolveAsync` walks a `RemoteSymbolLookupSet`, validates symbol names, strips leading `_` on Apple, uses `sys::DynamicLibrary::getAddressOfSymbol`, and returns `ExecutorSymbolDef` optionals. Dependencies are `sys::DynamicLibrary`, executor resolver abstractions, and `JITSymbolFlags`. Risk/study note: flags are always reported as `Exported` with a FIXME for accuracy, and required-missing behavior returns empty optionals rather than immediate errors.
