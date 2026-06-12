# Research: sources/llvm-project/lldb/source/Expression/IRExecutionUnit.cpp

## Purpose
`IRExecutionUnit.cpp` owns JIT execution of LLVM IR for LLDB expressions. It lowers an LLVM module through MCJIT, allocates target memory, remaps local section addresses to remote process addresses, resolves external symbols, writes code/data into the target, exposes a synthetic JIT module, and records JITted functions/globals.

## Important APIs/Data Structures
- `IRExecutionUnit` derives from `IRMemoryMap` and owns the LLVM context/module, execution engine, target/symbol context, CPU features, JIT records, failed lookups, and preferred modules.
- `AllocationRecord` tracks host address, process address, permissions, section type, size, alignment, section id, and name.
- `MemoryManager` wraps LLVM `SectionMemoryManager` and records code/data allocations.
- `GetRunnableInfo` is the main JIT/finalization entry point.
- `FindSymbol`, `FindInSymbols`, `FindInRuntimes`, and `FindInUserDefinedSymbols` implement external symbol resolution.
- `CommitAllocations`, `ReportAllocations`, `WriteData`, `GetRemoteAddressForLocal`, and `GetRemoteRangeForLocal` manage target memory.
- `GetJITModule` exposes JIT sections through `ObjectFileJIT`.

## Control Flow
`GetRunnableInfo` validates the process, avoids duplicate JIT work, installs an LLVM diagnostic handler, builds an execution engine with a custom memory manager, selects the target machine, optionally dumps object files, disables lazy compilation, and forces lowering of non-private functions. The memory manager records host-side sections as LLVM allocates them. LLDB then commits target allocations, maps section addresses back into LLVM for relocations, finalizes the object, registers global variables, writes section data to the process, reports unresolved symbols, and records remote entry/end addresses for the requested function.

## Dependencies
The file depends on LLVM execution-engine, object-cache, module, diagnostic, target-machine, and support APIs. LLDB dependencies include `IRMemoryMap`, `ObjectFileJIT`, `Expression`, `Debugger`, `Disassembler`, `Module`, `Section`, `SymbolContext`, `SymbolFile`, `Language`, `LanguageRuntime`, `Target`, `Process`, `HostInfo`, `DataExtractor`, logging, and status/error utilities.

## Integration Points
`ExpressionParser::PrepareForExecution` and `FunctionCaller` use this unit to obtain runnable function addresses. `PersistentExpressionState` registers JITted symbols from it. LLVM calls `MemoryManager::findSymbol` while relocating generated code. Runtime symbol lookup consults language runtimes and target persistent symbols. `GetJITModule` lets generated code/debug sections appear in the target module list.

## Risks
This file spans LLVM and live target process state. Symbol lookup order affects overload/static/internal symbol resolution; missing weak symbols intentionally resolve to zero. Allocation commit must avoid writing debug sections while still exposing them for object-file views. Relocation remapping must happen before `finalizeObject`. Errors from LLVM diagnostics, missing lowered functions, allocation failures, and unresolved lookups all need to propagate correctly. Some section-type mappings are surprising, such as `.data`/`__data` currently classified as code in this implementation.

## Test/Build Signals
Tests should cover JIT execution, unresolved symbol diagnostics, weak symbol behavior, C/C++ alternate mangling lookup, function-call-label resolution, runtime and persistent symbol lookup, static initializer discovery, object dumping, JIT module/debug-info exposure, allocation rollback, and disassembly logging. Build signals are sensitive to LLVM MCJIT/ExecutionEngine API changes and LLDB process, module, symbol, and object-file interfaces.
