# Research: sources/llvm-project/llvm/lib/CodeGen/TargetInstrInfo.cpp

Source group: `group-006314-73257db452f1`
Grouped report: `Docs/researches/groups/group-006314-73257db452f1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TargetInstrInfo.cpp`
Implements the target-independent default behavior for `llvm::TargetInstrInfo`, the core machine-instruction hook surface used after instruction selection. This file covers instruction metadata queries, commutation/predication helpers, load/store folding, rematerialization checks, machine-combiner pattern generation, scheduling/hazard defaults, outlining legality, and debug/value-description helpers.

Important symbols and configuration:
- Hidden CLI knobs: `disable-sched-hazard`, `acc-reassoc`, `acc-min-depth`, `acc-max-width`. These directly gate pre-RA hazard recognition and accumulator-chain reassociation aggressiveness.
- Core default hooks: `getRegClass`, `insertNoop`, `getInlineAsmLength`, `ReplaceTailWithBranchTo`, `commuteInstruction{,Impl}`, `PredicateInstruction`, `reMaterialize`, `duplicate`, `lowerCopy`, `isReMaterializableImpl`, `isSchedulingBoundary`, `CreateTarget{,MI,PostRA}HazardRecognizer`.
- Memory folding path is central: `foldMemoryOperand` handles generic FI folding, special-cases `STACKMAP`/`PATCHPOINT`/`STATEPOINT` via `foldPatchpoint`, and inline asm via `foldInlineAsmMemOperand`. It also attaches `MachineMemOperand`s and clones symbol metadata.
- Machine combiner support lives here: reassociation detection (`isReassociationCandidate`, `hasReassociableSibling`), opcode inversion handling (`getReassociationOpcodes`), alternative-sequence synthesis (`reassociateOps`, `genAlternativeCodeSequence`), and accumulator-tree rewriting (`getAccumulatorChain`, `reduceAccumulatorTree`).

Dependencies and integration role:
- Deeply coupled to CodeGen IR types: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `MachineFrameInfo`, `MachineMemOperand`, `LiveIntervals`, `VirtRegMap`, `StackMaps`, schedulers/hazard recognizers, and target descriptors (`TRI`, `TargetLowering`, `TargetFrameLowering`).
- Serves as the default implementation layer that backends inherit from and selectively override. Many methods are intentionally conservative or `llvm_unreachable`, forcing targets to define behavior where semantics or encoding are target-specific.
- Interfaces with multiple late backend passes: pre/post-RA scheduling, machine combiner, remat, copy lowering, stackmap/statepoint lowering, function outlining, MIR printing, and debug-info value tracking.

Risks and sharp edges:
- Many helpers assume common operand layouts (`def, src1, src2`) and explicit-register operands; unusual instructions must override or they silently become non-optimizable.
- Folding/reassociation manipulates kills, tied operands, subregs, implicit defs, and flags; correctness depends on subtle invariants. Comments already note a known weakness: accumulator rewriting can lose subregister information.
- `getInlineAsmLength` is intentionally approximate and only recognizes a restricted `.space` form; targets with variable-length instructions should override.
- Default hazard recognizers are permissive/basic. Targets relying on precise pipeline hazards must supply custom recognizers.
- Rematerialization logic is conservative but still depends on accurate `mayLoad`, invariance, physreg const-ness, and side-effect modeling.

Study notes:
- Read this as the semantic contract for target backends: every place that says “target should implement/override” marks a backend responsibility boundary.
- The most backend-sensitive areas are memory folding, copy lowering, reassociation legality/opcode inversion, and scheduling hazard hooks.
- For compiler-flow understanding, trace how `foldMemoryOperand`, `lowerCopy`, `genAlternativeCodeSequence`, and `getOutliningType` are consumed by later CodeGen passes.
