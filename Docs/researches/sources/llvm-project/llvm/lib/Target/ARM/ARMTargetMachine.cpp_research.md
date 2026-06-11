# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMTargetMachine.cpp

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMTargetMachine.cpp`
- Implements ARM target registration, target-machine construction, per-function subtarget caching, machine-scheduler creation, and the full ARM pass pipeline through `ARMPassConfig`.
- Key pieces are `LLVMInitializeARMTarget`, `createTLOF`, `getEffectiveRelocModel`, `ARMBaseTargetMachine::getSubtargetImpl`, and the ordered pass hooks: IR atomics/MVE/DSP/interleaving, pre-isel hardware loops and tail predication, GlobalISel stages, pre-regalloc pipelining/load-store opts, pre-sched pseudo expansion/KCFI/if-conversion, and final BTI/constant-islands/low-overhead-loop passes.
- This is the backend orchestration layer tying together `ARMSubtarget`, object-file lowering, sched mutations, and pass ordering; the biggest risk is correctness-sensitive ordering, especially around bundles, constant islands, branch-target insertion, and low-overhead-loop finalization.
