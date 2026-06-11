# Research: sources/llvm-project/llvm/lib/CodeGen/RegisterScavenging.cpp

Source group: `group-006301-3222184d5fe9`
Grouped report: `Docs/researches/groups/group-006301-3222184d5fe9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegisterScavenging.cpp`
Purpose: machine register scavenger implementation. It finds currently unused physical registers at a point in a basic block, or makes one available by spilling/restoring another register to an emergency slot.

Important symbols/configuration:
- `RegScavenger` methods: `init`, `enterBasicBlock`, `enterBasicBlockEnd`, `backward`, `isRegUsed`, `FindUnusedReg`, `getRegsAvailable`, `spill`, `scavengeRegisterBackwards`.
- `findSurvivorBackwards` searches backward for a physical register that survives longest without use/clobber, optionally respecting `RestoreAfter`.
- `scavengeVReg` and `scavengeFrameVirtualRegsInBlock` rewrite temporary frame-index-related virtual registers into scavenged physical registers within a block.
- Top-level helper `scavengeFrameVirtualRegs` processes the whole function and clears remaining vregs, marking `NoVRegs`.
- `ScavengerTest` is a standalone legacy pass for testing scavenging outside normal prolog/epilog insertion.

Dependencies:
- Uses `LiveRegUnits` for current physreg liveness, plus `MachineFrameInfo`, `TargetFrameLowering`, `TargetInstrInfo`, and `TargetRegisterInfo` for spill-slot selection and spill/reload emission.
- Relies on target hooks: `TRI->saveScavengerRegister`, `TRI->eliminateFrameIndex`, spill size/alignment queries, and allocation orders from register classes.

Integration role:
- Supports late codegen situations where a scratch physical register is needed after normal allocation assumptions are mostly fixed.
- Especially relevant for frame-index elimination and target-specific spill/reload lowering inside a single MBB.
- Operates locally within a block and assumes tight control over the inserted spill/reload sequence.

Risks:
- Strong single-basic-block assumptions: debug asserts require all defs/uses of scavenged vregs to stay within one MBB.
- Emergency spill-slot management is target-sensitive; failure to provide a valid slot or callback is fatal.
- The heuristic backward search is bounded (`InstrLimit = 25`), so it is pragmatic rather than globally optimal.

Study notes:
- The key flow is `scavengeRegisterBackwards` -> `findSurvivorBackwards` -> optional `spill`.
- `spill` is worth reading carefully because it mixes generic slot reuse, target custom save/restore hooks, and emergency FI elimination.
- This file is about physical scratch-register recovery, not general register allocation.
