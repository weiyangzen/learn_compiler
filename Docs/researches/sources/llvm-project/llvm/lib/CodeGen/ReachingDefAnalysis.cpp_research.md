# Research: sources/llvm-project/llvm/lib/CodeGen/ReachingDefAnalysis.cpp

Source group: `group-006299-59fe8ef2eeda`
Grouped report: `Docs/researches/groups/group-006299-59fe8ef2eeda_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ReachingDefAnalysis.cpp`
- Purpose: implements machine-level reaching-definition analysis for physical register units and stack-slot-like frame indices, plus legacy/new-pass-manager wrappers and a printer pass.
- Important symbols:
  - `ReachingDefAnalysis::run`, `ReachingDefInfo::run/init/traverse/reset/releaseMemory`.
  - Block processing pipeline: `enterBasicBlock`, `processDefs`, `leaveBasicBlock`, `reprocessBasicBlock`, `processBasicBlock`.
  - Query APIs: `getReachingDef`, `getReachingLocalMIDef`, `getGlobalReachingDefs`, `getGlobalUses`, `getLiveOuts`, `getUniqueReachingMIDef`, `getClearance`.
  - transform-safety helpers: `isSafeToMove{Forwards,Backwards}`, `isSafeToRemove`, `collectKilledOperands`, `isSafeToDefRegAt`.
- Configuration/behavior:
  - Requires `NoVRegs` machine-property; analysis works on physical regs (`TRI->regunits`) and stack slots encoded via `Register::index2StackSlot`.
  - Entry live-ins are modeled as synthetic defs using `FunctionLiveInMarker`; unknown/default state uses `ReachingDefDefaultVal`.
  - Loop handling is two-phase via `LoopTraversal`; loop blocks may be reprocessed once more predecessor info is known.
  - Out-of-block defs are stored relative to block end, while in-block processing uses instruction indices from block start (`CurInstr`).
- Dependencies:
  - `TargetRegisterInfo`, `TargetInstrInfo`, `TargetSubtargetInfo`, `LiveRegUnits`, `MachineFrameInfo`, `LoopTraversal`, and internal storage types like `MBBReachingDefs`.
  - Uses target hooks `isStoreToStackSlot` / `isStackSlotCopy` to treat frame-index defs.
- Integration role:
  - Supports downstream codegen reasoning about dataflow, dead-def chains, motion safety, liveness across CFG edges, and stack-slot def/use tracing.
  - Printer pass exposes analysis results for debugging.
- Risks:
  - Many queries are block-local or CFG-recursive approximations over reg-unit overlap; subtle target aliasing or stack-slot modeling gaps can change answers.
  - `getInstFromId` linearly scans the block; repeated use can be expensive.
  - `isSafeToMove` is intentionally conservative around side effects and any register mention in crossed instructions.
  - Analysis is only as accurate as target stack-slot classification and `liveins/liveouts`.
- Study notes:
  - The core abstraction is “latest reaching def per reg unit” rather than classic bitset gen/kill sets.
  - Negative reaching-def ids represent incoming defs from predecessors; nonnegative ids are local instruction indices.
  - Read `getGlobalUses` and `getLiveOuts` together to understand inter-block propagation.
