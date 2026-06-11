# Research: sources/llvm-project/llvm/lib/ExecutionEngine/ExecutionEngine.cpp

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/ExecutionEngine.cpp`
- Purpose: shared implementation for ExecutionEngine subclasses, covering module ownership, symbol/global mapping, constant evaluation, memory initialization, and `EngineBuilder`.
- Important symbols: `ExecutionEngine::Init`, `getMangledName`, `add/update/clearGlobalMapping`, `emitGlobals`, `emitGlobalVariable`, `InitializeMemory`, `getConstantValue`, `StoreValueToMemory`, `LoadValueFromMemory`, `runFunctionAsMain`, `EngineBuilder::create`.
- Dependencies/configuration: relies on LLVM IR types/constants, `DataLayout`, `Mangler`, `DynamicLibrary`, target registry/machine, and JIT interfaces like `MCJITMemoryManager` and `LegacyJITSymbolResolver`. Debug builds default `VerifyModules=true`.
- Integration role: base runtime used by interpreter/JIT implementations. It owns module lists, exposes C++ API behavior consumed by bindings, and bridges IR constants/global state into host memory.
- Risks: several areas are partial or host-assumptive: scalable vectors are explicitly unsupported, some long-double and endian paths are delicate, `getPointerToGlobalIfAvailable(StringRef)` is called while holding the same mutex from another locked method, and constant-expression handling is selective with fatal errors for unsupported opcodes/types.
- Study notes: split the file into three concerns: module/global bookkeeping, constant/value marshalling, and engine construction. `GVMemoryBlock` is a notable lifetime trick: it ties allocated memory to `GlobalVariable` destruction via `CallbackVH`.
