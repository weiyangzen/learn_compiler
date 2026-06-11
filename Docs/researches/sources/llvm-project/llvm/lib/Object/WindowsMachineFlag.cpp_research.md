# Research: sources/llvm-project/llvm/lib/Object/WindowsMachineFlag.cpp

Source group: `group-006369-c404fb053aeb`
Grouped report: `Docs/researches/groups/group-006369-c404fb053aeb_research.md`

## `sources/llvm-project/llvm/lib/Object/WindowsMachineFlag.cpp`
- Purpose: map textual `/machine:` spellings to COFF machine enums and back.
- Important symbols: `getMachineType(StringRef)` and `machineToStr(COFF::MachineTypes)`.
- Dependencies/integration: used by Windows/COFF-facing tooling such as resource-object generation; depends on `COFF.h` and `StringSwitch`.
- Risks/study notes: accepted spellings are a deliberate subset/superset aligned with Microsoft `lib.exe`; reverse mapping only handles known machine types and otherwise hits `llvm_unreachable`.
