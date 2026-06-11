# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFTargetMachine.h

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFTargetMachine.h`
Declares `BPFTargetMachine` with its owned object-file lowering and subtarget. Important APIs are `getSubtargetImpl`, `createPassConfig`, `getTargetTransformInfo`, `getObjFileLowering`, and `registerPassBuilderCallbacks`. This header is the root entry point that ties together most of the other files in the subset. Its design implies a mostly single-subtarget backend configuration model.
