# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64DeadRegisterDefinitionsPass.cpp

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64DeadRegisterDefinitionsPass.cpp`

Purpose: replaces dead virtual GPR defs with `WZR/XZR` when semantics permit, to make code friendlier to hardware register renaming.

Important symbols/configuration:
- `usesFrameIndex` blocks replacement before FI expansion.
- `atomicReadDroppedOnZero` enumerates atomic opcodes whose semantics change when destination becomes zero.
- `processMachineBasicBlock` scans explicit defs, checks deadness, tied operands, regclass membership, and zero-register conflicts.
- Stats: `NumDeadDefsReplaced`.

Dependencies/integration:
- Uses `MachineRegisterInfo` dead-use checks plus operand dead flags.
- Depends on `TargetInstrInfo::getRegClass` to decide whether a def can legally become `WZR` or `XZR`.
- Preserves CFG only.

Risks:
- Guard logic is opcode-list based for atomics; missing an affected opcode would be correctness-sensitive.
- Only one dead def per instruction is replaced because writing zero register twice in one instruction is disallowed by this code path.
- Works only on virtual defs expected before certain later lowering stages; physical-register cases are intentionally skipped.

Study notes:
- The pass explicitly avoids instructions already defining `WZR/XZR`.
- The comment references `atomicBarrierDroppedOnZero()` too, but only `atomicReadDroppedOnZero()` is visible in this prompt; the call site checks both.
