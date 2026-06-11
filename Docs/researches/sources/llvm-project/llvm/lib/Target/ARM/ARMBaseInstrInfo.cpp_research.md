# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMBaseInstrInfo.cpp

Source group: `group-006472-c34ddd189875`
Grouped report: `Docs/researches/groups/group-006472-c34ddd189875_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBaseInstrInfo.cpp`
- **Purpose:** central ARM backend `TargetInstrInfo` implementation for machine-level codegen. It covers branch analysis/mutation, predication, register copies, stack-slot spill/reload lowering, pseudo expansion, compare/if-conversion peepholes, scheduling/hazard hooks, latency/uop modeling, execution-domain switching, outlining support, and loop-pipelining support.

- **Important symbols and tables:**
  - `ARM_MLxEntry` / `ARM_MLxTable`: maps fused FP multiply-accumulate/subtract opcodes to decomposed mul + add/sub forms and hazard metadata.
  - `ARMBaseInstrInfo` ctor: seeds `MLxEntryMap` and `MLxHazardOpcodes`.
  - Hazard recognizers:
    - `CreateTargetHazardRecognizer`
    - `CreateTargetMIHazardRecognizer`
    - `CreateTargetPostRAHazardRecognizer`
    - combines generic recognizers with ARM-specific bank-conflict / FP-MLx handling depending on subtarget and scheduling phase.
  - Branch/predication core:
    - `analyzeBranch`, `insertBranch`, `removeBranch`, `reverseBranchCondition`
    - `isPredicated`, `PredicateInstruction`, `SubsumesPredicate`, `ClobbersPredicate`
    - special handling for Thumb IT blocks, `t2LoopEnd`, speculation barriers, SLS hardening, and hardware-loop forms.
  - Register/data movement:
    - `copyPhysReg`, `copyFromCPSR`, `copyToCPSR`
    - MVE predicate helper builders: `addUnpredicatedMveVpred*`, `addPredicatedMveVpred*`
    - execution-domain transforms in `getExecutionDomain` / `setExecutionDomain` rewrite VFP moves into NEON equivalents (`VORR`, `VGETLN`, `VSETLN`, `VEXT`).
  - Stack-slot lowering:
    - `storeRegToStackSlot`, `loadRegFromStackSlot`
    - `isStoreToStackSlot*`, `isLoadFromStackSlot*`
    - heavily keyed on spill size, register class, alignment, and subtarget features (NEON, MVE, v5TE, Thumb2).
  - Pseudo/materialization helpers:
    - `expandMEMCPY`, `expandPostRAPseudo`
    - `duplicateCPV`, `reMaterialize`, `duplicate`
    - `expandLoadStackGuardBase`
    - `rewriteARMFrameIndex`, `emitARMRegPlusImmediate`, `tryFoldSPUpdateIntoPushPop`.
  - Compare/peephole logic:
    - `analyzeCompare`, `optimizeCompareInstr`, `shouldSink`, `foldImmediate`, `findCMPToFoldIntoCBZ`
    - removes redundant `CMP/TST`, folds constants, and preserves condition-code semantics carefully.
  - Scheduling/latency model:
    - `getNumMicroOps`, `getOperandLatency`, `getInstrLatency`, `getPredicationCost`
    - custom modeling for LDM/STM/VLDM/VSTM, Swift load-store behavior, bundle handling, alignment-sensitive VLDn timing, and CPSR/branch interactions.
  - Outlining/pipelining:
    - `getOutliningCandidateInfo`, `getOutliningTypeImpl`, `buildOutlinedFrame`, `insertOutlinedCall`
    - local `OutlinerCosts`, `MachineOutlinerClass`, `MachineOutlinerMBBFlags`
    - local `ARMPipelinerLoopInfo` supports `t2Bcc` and `t2LoopEnd` loop forms with cross-iteration pressure checks.

- **Dependencies visible here:**
  - ARM backend types: `ARMSubtarget`, `ARMBaseRegisterInfo`, `ARMFunctionInfo`, `ARMConstantPoolValue`, `ARMHazardRecognizer`, `ARMAddressingModes`, `ARMBaseInfo`, MVE tail-predication utilities.
  - Generic CodeGen interfaces: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineFrameInfo`, `MachineRegisterInfo`, `TargetInstrInfo`, `ScheduleDAG`, `InstrItineraryData`, `TargetSchedModel`, outliner APIs, `CFIInstBuilder`.
  - Many decisions are feature-gated through `Subtarget` queries: Thumb/Thumb2, M-class, NEON, MVE, FP64, BTI/PAC, SLS hardening, min-size/opt-size, branch predictor presence, etc.

- **Integration role:**
  - This file is the ARM backend’s “policy hub” after instruction selection. Post-isel and post-RA passes call into it for legality checks, branch manipulation, stack slot formation, pseudo lowering, hazard recognition, and machine scheduling cost queries.
  - It also feeds later passes: if-conversion, machine outliner, post-RA scheduler, register scavenger/verifier compatibility, stack protector expansion, and software pipeliner.

- **Risks / fragile areas:**
  - Large opcode-switch logic is feature-sensitive and easy to regress when adding new ARM/Thumb/MVE forms.
  - Several routines depend on precise operand positions/optional defs (`CPSR`, predicates, writeback, bundled operands); incorrect tablegen or opcode shape changes can silently break them.
  - `duplicateCPV` explicitly notes a PIC/Thumb-mode assumption; callers appear constrained, but the function is not generally robust.
  - Stack/frame rewriting (`rewriteARMFrameIndex`, `checkAndUpdateStackOffset`) relies on addressing-mode encoding details and scaled immediates; off-by-scale bugs would be serious.
  - Compare optimization and execution-domain rewrites depend on liveness and implicit-register correctness; these are verifier-sensitive.
  - Outlining is conservative around `LR`, `R12`, `CPSR`, PAC/BTI, SP usage, and calls; subtle ABI/security mistakes would be high impact.

- **Study notes:**
  - Best reading order:
    1. branch/predication helpers
    2. `copyPhysReg` and stack-slot load/store logic
    3. compare/if-conversion peepholes
    4. latency/uop modeling
    5. outlining and pipelining support
  - When tracing a behavior, always pair opcode-specific transforms with the relevant `Subtarget` predicates; most complexity is “same IR intent, different machine legality/performance rule.”
  - `verifyInstruction` is a useful summary of backend invariants enforced late: no SelectionDAG-only pseudo flag ops, Thumb1 push/pop register restrictions, MVE lane-index validation, and legal addressing-mode immediates.
