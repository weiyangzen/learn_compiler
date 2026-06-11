# Research: sources/llvm-project/llvm/lib/Target/ARM/Thumb1InstrInfo.cpp

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb1InstrInfo.cpp`
Purpose: Thumb1 `TargetInstrInfo` implementation covering copies, stack slot loads/stores, stack-guard expansion, and a scheduling hook.

Important symbols/configuration:
- `getNop` uses `tMOVr r8, r8`.
- `copyPhysReg` chooses among `tMOVr`, `tMOVSr`, temp-register shuttling, or push/pop fallback depending on architecture level and available registers/CPSR.
- `storeRegToStackSlot` / `loadRegFromStackSlot` emit `tSTRspi` / `tLDRspi`.
- `expandLoadStackGuard` selects execute-only / DSO-local / literal-load forms.
- `canCopyGluedNodeDuringSchedule` allows cloning `tADCS`/`tSBCS` despite glue.

Dependencies:
- Uses `ARMSubtarget`, `LiveRegUnits`, frame info, stack protector metadata, and ARM opcode/register-class knowledge.

Integration role:
- Provides Thumb1-legal instruction selection for generic backend services like spills and register copies.
- Hides Thumb1 encoding gaps behind multi-instruction fallbacks.

Risks:
- `copyPhysReg` is correctness-sensitive because Thumb1 low-register copies are restricted and CPSR clobbering matters on pre-v6.
- Stack-guard expansion path selection depends on code model details like execute-only and DSO locality.

Study notes:
- The push/pop fallback in `copyPhysReg` is a good example of LLVM preferring correctness over elegance when encoding space is limited.
- This file complements, rather than replaces, common ARM instruction info in the base class.
