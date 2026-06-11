# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMSubtarget.h

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSubtarget.h`
- Declares the ARM subtarget object that stores generated feature bits, processor family/class/arch enums, scheduling state, ABI/OS properties, and owned lowering/scheduling components.
- Important APIs include inline-threshold helpers for memcpy/TP loops, environment and ABI queries, scheduler-enablement hooks, register-allocation and push/pop split policy, MVE cost factor access, and accessors for `ARMSelectionDAGInfo`, `ARMTargetLowering`, frame/register info, and GlobalISel objects.
- This is the backend’s central configuration surface and is widely depended on by target machine, lowering, frame setup, and passes; the main study note is that many higher-level policies are encoded as convenience getters over underlying feature bits and target-triple state.
