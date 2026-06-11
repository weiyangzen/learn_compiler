# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/ExecutionEngine.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/ExecutionEngine.h`
- Purpose: top-level abstract API for LLVM execution backends (interpreter / JIT / MCJIT) plus `EngineBuilder`. Important symbols are `ExecutionEngineState` for global-name/address maps, `ExecutionEngine` for module management, symbol lookup, codegen/finalization hooks, and `EngineBuilder` for target / memory-manager / resolver selection.
- Dependencies / integration: ties IR (`Module`, `Function`, `GlobalValue`, `DataLayout`) to target codegen (`TargetMachine`, `TargetOptions`) and object ingestion (`ObjectFile`, `Archive`). Risks and study notes: ownership is subtle (`removeModule` explicitly calls out “stealth ownership transfer”), many APIs are deprecated in favor of address-based lookups, `DataLayout` is context-sensitive, and thread-safety is partial (`lock` plus comments about lazy compilation hazards).
