# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeExeSymbol.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeExeSymbol.cpp`
- Represents the PDB global/exe scope. It caches a `DbiStream*` and routes `findChildren()` for compilands, arrays, enums, pointers, UDTs, vtable shapes, function signatures, and typedef-like globals.
- Also exposes PDB identity and DBI-derived properties: age, GUID, file path, C types presence, and stripped/private symbol status.
- Integration is the root symbol returned by `NativeSession::getGlobalScope()`. Risk: missing DBI/info streams are silently converted to default values after `consumeError`.
