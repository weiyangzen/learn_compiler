# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRALongBranchReg.h

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRALongBranchReg.h`
- Declares the new-pass-manager wrapper `GCNPreRALongBranchRegPass`.
- Public API is only `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Integration role: pipeline hook for the SGPR-reservation heuristic implemented in the `.cpp`.
- Study note: all interesting semantics live in `SIMachineFunctionInfo` and the instruction-info branch-range query, not in this header.
