# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRAOptimizations.h

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRAOptimizations.h`
- Declares the new-pass-manager wrapper `GCNPreRAOptimizationsPass`.
- Exposes only the standard `run(MachineFunction &, MachineFunctionAnalysisManager &)` entry point.
- Integration role: hook for the pre-RA MIR canonicalizations and allocation-hint insertion implemented in the `.cpp`.
- Study note: this header is intentionally thin; the pass’s actual scope is broader than its name suggests because it includes both rematerialization-oriented folding and allocator steering.
