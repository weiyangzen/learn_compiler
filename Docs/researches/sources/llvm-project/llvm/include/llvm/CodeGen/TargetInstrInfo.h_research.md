# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TargetInstrInfo.h

Source group: `group-006181-e7429101f628`
Grouped report: `Docs/researches/groups/group-006181-e7429101f628_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetInstrInfo.h`
- Purpose: declares `llvm::TargetInstrInfo`, the main target backend interface that extends `MCInstrInfo` with codegen-facing semantics for machine instructions. It centralizes target hooks for instruction properties, stack slot loads/stores, branching, predication, rematerialization, scheduling, outlining, machine combiner transforms, memory folding/unfolding, and MIR serialization.
- Core state: the class stores `TRI` (`TargetRegisterInfo`), `RegClassByHwMode`, and special opcodes for call-frame setup/destroy, catch-return, and return. `getOpRegClassID()` is the visible bridge from `MCOperandInfo` to subtarget-specific register classes.
- Important helper types:
  - `DestSourcePair` models copy-like instructions.
  - `RegImmPair` models `reg + immediate` patterns.
  - `ExtAddrMode` models foldable addressing expressions with `BaseReg`, `ScaledReg`, `Scale`, `Displacement`, and extension `Formula`.
  - `RegSubRegPair` / `RegSubRegPairAndIdx` support register/subregister modeling and are reused in subreg decomposition helpers.
  - `MachineBranchPredicate` abstracts branch condition analysis at `MachineFunction` level.
  - `PipelinerLoopInfo` is a target-supplied object for software pipelining loop analysis and mutation.
- Instruction classification hooks: `isReMaterializable`, `isTriviallyReMaterializable`, `isGlobalMemoryObject`, `isIgnorableUse`, `isAsCheapAsAMove`, `shouldSink`, `shouldHoist`, `isPredicable`, `isSchedulingBoundary`, `isTailCall`, `isBasicBlockPrologue`, `isFunctionSafeToSplit`, and many others define target-dependent legality/profitability used by generic passes.
- Stack/frame interfaces: `isLoadFromStackSlot`, `isStoreToStackSlot`, `hasLoadFromStackSlot`, `hasStoreToStackSlot`, `isStackSlotCopy`, `storeRegToStackSlot`, `loadRegFromStackSlot`, `getFrameSize`, `getFrameTotalSize`, and `getCallFrameSizeAt` are the core ABI-sensitive hooks for register allocation, spill/reload, and frame lowering.
- Branch/control-flow interfaces: `analyzeBranch`, `analyzeBranchPredicate`, `removeBranch`, `insertBranch`, `reverseBranchCondition`, `getBranchDestBlock`, `insertIndirectBranch`, `replaceBranchWithTailCall`, and tail-call predicates define the contract required by CFG simplification, branch folding, tail merging, and if-conversion.
- Addressing/memory folding interfaces: `foldMemoryOperand`, `unfoldMemoryOperand`, `getMemOperandWithOffset`, `getMemOperandsWithOffsetWidth`, `getBaseAndOffsetPosition`, `getAddrModeFromMemoryOp`, `canFoldIntoAddrMode`, and `emitLdStWithAddr` expose target knowledge about folded addressing forms and memory operands.
- Scheduling/performance interfaces: latency and hazard hooks (`getOperandLatency`, `getInstrLatency`, `getNumMicroOps`, `CreateTargetHazardRecognizer`, `CreateTargetScheduleState`, `shouldScheduleLoadsNear`, `shouldClusterMemOps`, partial-register-clearance hooks) show that this header is a major boundary between generic schedulers and microarchitecture-specific behavior.
- MachineCombiner/reassociation support is substantial: `getMachineCombinerPatterns`, `genAlternativeCodeSequence`, `isAssociativeAndCommutative`, `getAccumulatorReassociationPatterns`, `reassociateOps`, `getReassociationOpcodes`, and related helpers allow targets to teach generic passes target-profitable algebraic rewrites.
- Outlining support: `getOutliningCandidateInfo`, `getOutliningType`, `isMBBSafeToOutlineFrom`, `getOutlinableRanges`, `buildOutlinedFrame`, `insertOutlinedCall`, `mergeOutliningCandidateAttributes`, `isFunctionSafeToOutlineFrom`, and `shouldOutlineFromFunctionByDefault` define the machine outliner integration surface.
- MIR/tooling relevance: `getMIRFormatter`, serializable target-index/target-flag queries, `createMIROperandComment`, and `getFrameIndexOperands` matter for MIR parsing/printing and for preserving target-specific machine operand semantics.
- Dependencies visible in this header: broad coupling to LLVM CodeGen IR (`MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `LiveIntervals`, `VirtRegMap`, `MachineOutliner`, `RegisterClassInfo`, schedulers, loop info) plus MC layer types (`MCInstrInfo`, `MCInst`, `MCAsmInfo`). This is a high-fanout interface consumed by most backend passes.
- Integration role: generic codegen passes depend on default implementations here and selectively dispatch into target overrides. Backends that omit required overrides will hit `llvm_unreachable` in key paths such as branching, physreg copies, spills/reloads, indirect branches, outlining, clear-register emission, and some clustering/addressing hooks.
- Risks:
  - Many APIs are optional in type but mandatory in practice for specific passes; incorrect defaults can silently disable optimizations or cause late crashes.
  - Several hooks are heuristic-only by contract (`PostFE` stack slot queries, load/store stack-slot detection hints, clustering, if-conversion profitability), so callers must not treat them as proof.
  - The interface is wide and cross-cutting; backend overrides can easily become inconsistent across branch analysis, predication, memory folding, and scheduling semantics.
  - ABI/codegen correctness is sensitive around stack slot size/offset computation, frame pseudo interpretation, tail calls, and rematerialization legality.
- Study notes: read this as the backend “machine instruction semantics” contract, not merely an opcode table. The most important clusters to track are: stack/frame hooks, branch analysis/editing hooks, fold/unfold memory hooks, scheduling/latency hooks, and outliner/pipeliner interfaces. A useful follow-up is to compare this header with one concrete target’s `TargetInstrInfo` implementation to see which hooks are truly required versus performance-oriented.
