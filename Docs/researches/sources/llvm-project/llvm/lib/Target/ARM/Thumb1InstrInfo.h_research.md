# Research: sources/llvm-project/llvm/lib/Target/ARM/Thumb1InstrInfo.h

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb1InstrInfo.h`
Purpose: Thumb1 instruction-info class declaration.

Important symbols/configuration:
- Declares overrides for NOP selection, unindexed opcode query, physical register copy, stack slot load/store, and glued-node scheduling behavior.
- Holds a `ThumbRegisterInfo RI` member and exposes it via `getRegisterInfo()`.

Dependencies:
- Extends `ARMBaseInstrInfo`; includes `ThumbRegisterInfo.h`.

Integration role:
- Binds Thumb1 instruction semantics and register-info access into one target-instr-info object.

Risks:
- Minimal; mainly interface synchronization with the implementation.

Study notes:
- The private `expandLoadStackGuard` override shows stack protector lowering is target-instr-info-driven.
