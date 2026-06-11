# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiDelaySlotFiller.cpp

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiDelaySlotFiller.cpp`
- Purpose: machine-function pass that fills Lanai branch/return delay slots with safe instructions or NOPs.
- Important symbols/config: `Filler` pass, statistic `FilledSlots`, CLI knob `-lanai-nop-delay-filler`, `findDelayInstr`, `delayHasHazard`, `insertDefsUses`, RET-specific two-slot handling, and bundling via `MIBundleBuilder`.
- Dependencies/integration: requires no virtual registers; relies on `TargetInstrInfo`, `TargetRegisterInfo`, and instruction descriptors’ `hasDelaySlot`.
- Risks/study notes: hazard model is local and conservative; RET is special-cased based on expected epilogue pattern, so epilogue-generation changes can silently break this assumption.
