# Research: sources/llvm-project/llvm/lib/MCA/HardwareUnits/RegisterFile.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/RegisterFile.cpp`
- Purpose: implements register renaming, physical register accounting, RAW hazard detection, partial-write handling, and move elimination.
- Important symbols: `WriteRef`, `RegisterFile::initialize`, `addRegisterFile`, `addRegisterWrite`, `removeRegisterWrite`, `collectWrites`, `checkRAWHazards`, `addRegisterRead`, `tryEliminateMoveOrSwap`, `isAvailable`.
- Dependencies/integration: tied deeply to `MCRegisterInfo`, `MCSchedModel` extra register-file metadata, `Instruction` read/write states, and `MCSubtargetInfo::getReadAdvanceCycles`. Dispatch and retire stages call into it on write creation/execution/removal.
- Risks/study notes: this is one of the core accuracy components. Subregister/superregister propagation, `RenameAs`, `AliasRegID`, zero-register tracking, and negative read-advance handling are subtle. Move elimination only supports very constrained patterns. Overlapping non-default register files emit warnings and may reduce modeling accuracy.
