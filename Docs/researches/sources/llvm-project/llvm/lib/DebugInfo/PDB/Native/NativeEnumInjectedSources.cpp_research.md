# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeEnumInjectedSources.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeEnumInjectedSources.cpp`
- Enumerator and adapter for injected sources. `NativeInjectedSource` exposes metadata from `SrcHeaderBlockEntry` plus lazy code loading from `/src/files/<virtual-name>`.
- Depends on `PDBFile`, `InjectedSourceStream`, and `PDBStringTable`; `readStreamData()` handles possibly non-contiguous stream chunks. Errors while loading code are swallowed into placeholder strings.
- Integration role is session-facing `IPDBInjectedSource` support. Risk: `getCode()` defers validation and converts failures into user-visible strings instead of surfacing `Error`.
