# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMTargetMachine.h

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMTargetMachine.h`
- Declares `ARMBaseTargetMachine` plus LE/BE derived target machines, exposing the pass-pipeline hooks, subtarget lookup, TTI, object-file lowering, machine scheduler factories, and YAML machine-function-info serialization.
- Important policy helpers here are ABI classification (`isAAPCS_ABI`, `isTargetHardFloat`), indirect-symbol handling, `isNoopAddrSpaceCast`, and the explicit deletion of a parameterless `getSubtargetImpl()` to force function-specific subtarget use.
- Integration is straightforward: this is the public target-machine façade used by LLVM core codegen; study it alongside `ARMSubtarget` to understand what is global-per-TM versus cached per-function state.
