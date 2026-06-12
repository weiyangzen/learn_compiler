# Research: sources/llvm-project/lldb/include/lldb/Expression/IRExecutionUnit.h

## Purpose
Declares the object that holds LLVM IR for an expression and, when needed, manages JIT emission, target memory allocation, symbol lookup, and synthetic object-file exposure for that code.

## Important APIs/Data Structures
`IRExecutionUnit` derives from `IRMemoryMap` and `ObjectFileJITDelegate`. Public APIs include `GetRunnableInfo`, `WriteNow`, `FreeNow`, `GetJITModule`, `FindSymbol`, `GetStaticInitializers`, and accessors for `JittedFunction`/`JittedGlobalVariable`. The nested `MemoryManager` extends `llvm::SectionMemoryManager`; `AllocationRecord` tracks JIT section allocation metadata.

## Control Flow
The expression parser provides an LLVM context/module and target/symbol context. The JIT memory manager allocates local code/data sections, records them, resolves external symbols, then `CommitAllocations`, `ReportAllocations`, and `WriteData` copy them into the target process. `GetRunnableInfo` returns load-address bounds for the named expression function.

## Dependencies
Uses LLVM `Module`, `ExecutionEngine`, `ObjectCache`, and `SectionMemoryManager`; LLDB `ModuleList`, `IRMemoryMap`, `ObjectFileJIT`, `SymbolContext`, `DataBufferHeap`, and core target/process abstractions.

## Integration Points
Central integration point for interpreted/JIT user expressions, function callers, utility functions, JIT-backed modules, section lists, and target process memory. It also prefers selected modules during symbol lookup.

## Risks
Allocation relocation is stateful and failure requires careful cleanup. Weak-symbol handling, leading-underscore stripping, late allocations after reporting, and instruction-cache finalization are subtle. A stale local-to-remote address map can make symbol addresses or disassembly wrong.

## Test/Build Signals
Builds require LLVM execution-engine headers and LLDB expression/target types. Tests should cover successful JIT, missing symbols including weak symbols, preferred-module lookup, static initializers, allocation failure rollback, and symbol/section population through `ObjectFileJIT`.
