# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRInstrInfo.h

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRInstrInfo.h`
- Purpose: public interface for AVR instruction information and AVR-specific condition/operand flag enums.
- Important symbols: `AVRCC::CondCodes` defines backend condition code ABI shared with lowering and TableGen patterns; `AVRII::TOF` defines symbol target flags for low/high/negated reloc fragments. `AVRInstrInfo` exposes branch helpers and core `TargetInstrInfo` overrides.
- Integration role: consumed by lowering (`AVRISelLowering.cpp`), MC lowering (`AVRMCInstLower.cpp`), register info, and any code needing AVR branch condition translation.
- Dependencies: includes `AVRRegisterInfo.h` and generated `AVRGenInstrInfo.inc`.
- Risks/study notes: `AVRCC::CondCodes` must stay synchronized with `AVRInstrInfo.td` condition leaf values; `AVRII::TOF` must stay aligned with `AVRMCInstLower` relocation lowering logic.
