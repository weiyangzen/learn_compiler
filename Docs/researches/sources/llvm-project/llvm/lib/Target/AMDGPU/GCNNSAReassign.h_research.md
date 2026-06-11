# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNNSAReassign.h

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNNSAReassign.h`
- Declares the new-pass-manager wrapper `GCNNSAReassignPass`.
- The only public API is `run(MachineFunction &, MachineFunctionAnalysisManager &)`, matching the implementation’s use of `VirtRegMapAnalysis`, `LiveRegMatrixAnalysis`, and `LiveIntervalsAnalysis`.
- Integration role: this is a thin entry point; all substantive policy is in the `.cpp`.
- Study note: because the header is minimal, the implementation must be read alongside pass-pipeline registration elsewhere to understand when reassignment happens relative to shrinking and RA cleanup.
