# Research: sources/llvm-project/llvm/lib/DebugInfo/DWARF/LowLevel/DWARFUnwindTable.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/LowLevel/DWARFUnwindTable.cpp`
- Purpose: interprets parsed CFI instructions into unwind-table rows and register/CFA location rules.
- Important symbols: `UnwindLocation` factory helpers, `UnwindLocation::operator==`, and `parseRows`.
- Dependencies: `CFIProgram`, `UnwindRow`, register-location containers, DWARF call-frame opcodes, target architecture via `Triple`, and LLVM `Expected/Error`.
- Integration role: this is the semantic execution engine for CFI programs after instruction decoding; it produces row snapshots suitable for consumers of unwind info.
- Risks: behavior is architecture-sensitive for `DW_CFA_GNU_window_save`; invalid state transitions are hard errors (`restore_state` without stack entry, `def_cfa_offset` before a register-based CFA). Unsupported opcodes/architectures return explicit errors instead of partial results.
- Study notes: row materialization happens on address-advancing ops and `set_loc`; remember/restore state snapshots both CFA and full register rules.
