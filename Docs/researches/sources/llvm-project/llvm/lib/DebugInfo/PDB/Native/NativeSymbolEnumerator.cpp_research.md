# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeSymbolEnumerator.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeSymbolEnumerator.cpp`
- Represents enum members (`EnumeratorRecord`) as `PDB_SymType::Data` symbols under a `NativeTypeEnum` parent.
- Key behavior is `getValue()`, which converts APSInt-like stored values into a `Variant` based on the enum’s underlying `NativeTypeBuiltin`.
- Integration is via `NativeTypeEnum`’s child enumeration. Risk: only a subset of builtin kinds is handled; unsupported cases hit assertions and then fall back to signed-extension output.
