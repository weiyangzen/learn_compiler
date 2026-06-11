# Research: sources/llvm-project/llvm/lib/ExecutionEngine/MCJIT/MCJIT.cpp

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/MCJIT/MCJIT.cpp`
Implements the legacy MCJIT engine: module ownership/state transitions, object emission via `TargetMachine`, loading through `RuntimeDyld`, archive lookup, symbol resolution, event listener notification, and limited `runFunction` support. Key routines are `createJIT`, constructor/destructor, `emitObject`, `generateCodeForModule`, `finalizeLoadedModules`, `finalizeObject`, `findSymbol`, `getFunctionAddress`, `getPointerToFunction`, and `notifyObjectLoaded`; `LinkingSymbolResolver` first searches the engine’s own symbols before delegating. Dependencies are broad: `ExecutionEngine`, `RuntimeDyld`, `SectionMemoryManager`, `TargetMachine`, `Mangler`, object/archive parsing, dynamic library lookup, and JIT event listeners. Risks/study notes: heavy global locking, many fatal-error paths instead of recoverable errors, manual module ownership workaround due to `ExecutionEngine` base-class behavior, and `runFunction` supports only a narrow set of calling conventions/signatures.
