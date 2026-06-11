# Research: sources/llvm-project/llvm/lib/Target/ARM/Thumb2ITBlockPass.cpp

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb2ITBlockPass.cpp`
Purpose: post-regalloc `MachineFunctionPass` that inserts Thumb-2 `IT` instructions and bundles following predicated instructions into legal IT blocks.

Important symbols/configuration:
- Requires `NoVRegs`.
- Tracks statistics `NumITs` and `NumMovedInsts`.
- Core methods: `InsertITInstructions` and `MoveCopyOutOfITBlock`.
- Utility helpers: `TrackDefUses`, `ClearKillFlags`, `isCopy`.

Dependencies:
- Uses `Thumb2InstrInfo`, `ARMFunctionInfo`, `TargetRegisterInfo`, instruction bundles, and ARM predicate helpers (`getITInstrPredicate`).

Integration role:
- Converts per-instruction condition codes in machine IR into actual Thumb2 IT encoding structure.
- Optionally moves plain copies ahead of the IT instruction to merge adjacent conditional ops into a larger block, while respecting def/use hazards and CPSR behavior.
- Sets `AFI->setHasITBlocks(true)` so later code understands IT presence.

Risks:
- IT block formation is limited by branch/return placement, register hazards, and `-arm-restrict-it`.
- Moving copies is intentionally conservative; mishandling CPSR-defining copies or kill flags would break semantics.
- The pass assumes predicated branch instructions are not IT-block members and normalizes them via `getITInstrPredicate`.

Study notes:
- This is the Thumb scalar analogue of `MVEVPTBlockPass`.
- The bundling step matters because later passes/schedulers treat IT blocks structurally.
