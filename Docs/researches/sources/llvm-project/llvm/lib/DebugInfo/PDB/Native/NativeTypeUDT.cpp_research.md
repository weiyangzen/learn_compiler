# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeUDT.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeUDT.cpp`
- Represents class/struct/interface/union type records, or modifier-decorated wrappers around an existing UDT symbol.
- Exposes name, size, UDT kind, vtable shape, and many `ClassOptions`-derived traits; modifier wrappers forward most behavior to `UnmodifiedType` while overlaying const/volatile/unaligned.
- Integration is through `SymbolCache` and TPI lookups. Risk: several DIA-style properties (`isInterfaceUdt`, `isRefUdt`, `isValueUdt`) are hardcoded false, so coverage is incomplete.
