# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/LowLevel/DWARFUnwindTable.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/DWARF/LowLevel/DWARFUnwindTable.h`
Defines low-level DWARF CFI unwind state representations and the `parseRows` entry point. Core symbols are `UnwindLocation` (location rule enum plus register/offset/expression state), `RegisterLocations` (map-backed register rule store), `UnwindRow` (optional PC, CFA rule, register rules), and `UnwindTable` (ordered row container). It depends on DWARF CFI/expression types, `Expected`, `SmallVector`, and STL maps/vectors; this header is the bridge between raw CFI programs and a structured unwind table usable by debuggers/unwinders. Risks/study notes: rule semantics rely on `Dereference`, optional address spaces, and mutable setters for CFA evolution during opcode interpretation; `parseRows` is where state-machine correctness and restore/remember handling matter.
