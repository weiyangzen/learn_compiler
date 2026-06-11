# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNNSAReassign.cpp

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNNSAReassign.cpp`
- Implements a post-allocation-style MIR optimization that tries to reassign NSA image instruction address VGPRs from non-contiguous to contiguous physical registers so later shrinking can use sequential encodings.
- `GCNNSAReassignImpl` depends on `VirtRegMap`, `LiveRegMatrix`, and `LiveIntervals`, and is gated by subtarget support for both NSA and non-NSA encodings.
- `CheckNSA` classifies instructions as not NSA, fixed/unmodifiable, contiguous, or non-contiguous. The “fixed” class covers many bailout cases: physregs, wider-than-32-bit tuples, subregs, pre-split regs, copies, missing intervals, or unassigned regs.
- `scavengeRegs`, `canAssign`, and `tryAssignRegisters` form the core relocation mechanism: temporarily unassign current physregs, test interference on candidate contiguous VGPR ranges, and commit if free.
- The main `run` loop gathers candidate instructions, tries to scavenge a contiguous block for each non-contiguous one, and rejects a successful reassignment if it would regress another already-contiguous NSA instruction within the overlapping live range window.
- Integration role: this pass tunes physical allocation after RA analyses exist, using occupancy-derived VGPR limits from `SIMachineFunctionInfo`.
- Risks/study notes: the pass is intentionally conservative and may skip many legal cases. It also works around a known `LiveRegMatrix`/split inconsistency (`#48911`). Both legacy and new-PM wrappers report all analyses preserved even though physreg assignments are changed, so correctness relies on the mutation staying within those analyses’ maintained invariants.
