# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNHazardRecognizer.h

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNHazardRecognizer.h`
- Declares `GCNHazardRecognizer`, a final `ScheduleHazardRecognizer` implementation for GCN.
- Important API surface: `EmitInstruction`, `getHazardType`, `getHazardWaitStates`, `PreEmitNoops`, `AdvanceCycle`, `ShouldPreferAnother`, and `Reset`. These are the scheduler-facing hooks.
- Important internal abstractions are callback typedefs `IsHazardFn`, `IsExpiredFn`, and `GetNumWaitStatesFn`, which support the generic backward-scanning helpers implemented in the `.cpp`.
- State/config members mirror the implementation: scheduler mode bit, emitted-instruction history, `MachineFunction`/subtarget/instr-info/register-info/sched-model references, optional loop info for WMMA hoisting, LDS-branch-VMEM fixup enablement, and mutable clause bitvectors.
- The private method list reveals the scope: hazard checks for many instruction classes plus fixup helpers for VMEM/SMEM/WMMA/MAI/export/`S_GETREG`/scratch-base issues.
- Integration role: this header is the contract between AMDGPU scheduling passes and the hazard logic; most other scheduler code only needs this interface, not the hazard details.
- Risks/study notes: the class is stateful and mutable even in nominally query-style operations, so call ordering matters. The declaration count also signals that reading the implementation by category rather than top-to-bottom is more tractable.
