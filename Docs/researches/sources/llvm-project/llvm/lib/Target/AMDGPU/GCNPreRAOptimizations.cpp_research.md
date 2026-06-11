# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRAOptimizations.cpp

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNPreRAOptimizations.cpp`
- Implements several pre-RA MIR optimizations: folding split 64-bit SGPR immediate initialization into `S_MOV_B64_IMM_PSEUDO`, improving AGPR copy sources, adding True16 allocation hints, and protecting BVH stack source tuples with implicit uses.
- `processReg` is the main register-local routine. For SGPR64 it looks for exactly two `S_MOV_B32` subreg defs and replaces them with one pseudo-immediate move, updating `LiveIntervals`. For AGPR destinations it can rewrite AGPR-to-AGPR `COPY` to use the original `V_ACCVGPR_WRITE_B32_e64` source and then rebuild affected intervals.
- `hintTrue16Copy` emits register-allocation hints that prefer matching `VGPR_16` values with the `lo16` half of `VGPR_32`, enabling later COPY elimination on subtargets with real True16 instructions.
- `optimizeBVHStack` detects `DS_BVH_STACK_*` instructions fed by BVH image ops, then adds implicit uses of the full source registers to prevent partial reallocation that would force an early BVH wait.
- `run` iterates virtual registers with live intervals, filters to SGPR64 or AGPR classes depending on subtarget generation, applies `processReg`, then scans instructions for COPY/BVH stack follow-up optimizations.
- Integration role: this pass sits before RA so rematerialization and allocator decisions can benefit from the transformed pseudos and hints.
- Risks/study notes: the pattern matching is narrow by design and returns early on many mixed-definition cases. The pass rebuilds live intervals repeatedly and claims all analyses preserved, so its correctness depends on explicit LIS maintenance being complete.
