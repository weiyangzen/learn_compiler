# Research: sources/llvm-project/llvm/lib/Target/ARM/Thumb2InstrInfo.cpp

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb2InstrInfo.cpp`
Purpose: Thumb2 `TargetInstrInfo` implementation plus shared Thumb2 helper functions for predicates, VPT predicates, frame-index rewriting, and large immediate materialization.

Important symbols/configuration:
- Hidden knobs: `old-thumb2-ifcvt`, `prefer-no-csel`.
- Core methods: `ReplaceTailWithBranchTo`, `isLegalToSplitMBBAt`, `optimizeSelect`, `copyPhysReg`, stack slot load/store, `expandLoadStackGuard`, `commuteInstructionImpl`, `isSchedulingBoundary`.
- Free helpers:
  - `emitT2RegPlusImmediate`
  - `rewriteT2FrameIndex`
  - `getITInstrPredicate`
  - `findFirstVPTPredOperandIdx`, `findVPTInactiveOperandIdx`, `getVPTInstrPredicate`
  - `recomputeVPTBlockMask`

Dependencies:
- Depends on `ARMBaseInstrInfo`, `ARMFunctionInfo`, `ARMSubtarget`, addressing-mode helpers, and MVE VPT predicate layout conventions.

Integration role:
- Central Thumb2 backend utility layer used by many passes.
- Handles Thumb2-specific branch-tail replacement with IT mask repair, CSEL fallback for select optimization on v8.1-M, legal frame-index rewriting across many addressing modes, and VPT predicate introspection/rewrite support for MVE passes.

Risks:
- `rewriteT2FrameIndex` is particularly complex: many address modes, SP/non-SP opcode variants, scaled immediates, sign handling, and register-class constraints.
- `recomputeVPTBlockMask` assumes the surrounding predicated block structure remains well-formed.
- `optimizeSelect` introduces `t2CSEL` only for virtual destinations and under subtarget/option constraints.

Study notes:
- This file is both an instruction-info implementation and a utility hub for Thumb2/MVE predicate mechanics.
- The VPT helper APIs defined here are foundational for the MVE passes in this work item.
