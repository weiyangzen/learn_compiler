# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.h

Source group: `group-006272-c6e35aab772c`
Grouped report: `Docs/researches/groups/group-006272-c6e35aab772c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.h`
Purpose: public/internal declaration surface for DWARF debug emission state and helper data structures.

Important symbols/configuration:
- `DbgEntity` is the common base for `DbgVariable` and `DbgLabel`.
- `Loc` namespace defines location-state variants:
  - `Single`: one `DbgValueLoc`
  - `Multi`: index/tag into `DebugLocStream`
  - `MMI`: frame-index based locations from MachineModuleInfo side tables
  - `EntryValue`: register entry-value fragments
- `DbgVariable` stores one of those variants via `std::variant`, plus helpers like `getTag`, `isArtificial`, `isObjectPointer`.
- `DbgCallSiteParam`, `SymbolCU`, and `AccelTableKind` capture call-site params, arange ownership, and accel-table mode.
- `DwarfDebug` owns CU maps, concrete entities, loc streams, accel tables, address pool, split-DWARF holders, type-unit tracking, tuning flags, and per-function state.

Dependencies:
- Builds on `DebugHandlerBase`, `DwarfFile`, `DebugLocEntry`, `DebugLocStream`, `AddressPool`, `DbgEntityHistoryCalculator`, `MCDwarf`, and LLVM debug metadata classes.

Integration role:
- Declares the main hooks used by `AsmPrinter`: `beginModule`, `endModule`, `beginInstruction`, `beginCodeAlignment`, `beginFunctionImpl`, `endFunctionImpl`.
- Exposes target customization points: base-address reset, expression adjustment, target variable attributes, compile-unit range attachment, target-specific source-line recording.
- Provides accessors controlling downstream consumers such as compile units and expression emitters.

Risks:
- State surface is large and highly mutable; correctness depends on coordinated use of many booleans and caches.
- Variant-based variable storage is compact but makes invalid state combinations possible if callers misuse `emplace`/`holds`.
- Ownership/lifetime is subtle: `ConcreteEntities`, `ScopeVariables`, CU maps, and abstract entities are interdependent.

Study notes:
- Read this header as the data model for `DwarfDebug.cpp`: entity classes first, then `DwarfDebug` members, then lifecycle and emission APIs.
