# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSetWavePriority.cpp

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSetWavePriority.cpp`
- Purpose: machine pass that temporarily raises wave priority for entry shaders until the last relevant VMEM-load region, then lowers it, aiming to help younger waves issue VMEM too.
- Main algorithm: computes per-MBB `MBBInfo` in post-order, tracking leading VALU count, whether a VMEM load is reachable with a sufficiently long following VALU sequence, and the last VMEM load in the block.
- Configuration: hidden cl option `amdgpu-set-wave-priority-valu-insts-threshold` (default 100) and optional function attribute `amdgpu-wave-priority-threshold` override the VALU threshold.
- Emitted instruction: `S_SETPRIO`, built by `BuildSetprioMI`, using high priority `3` at function entry and low priority `0` where control exits VMEM-reachable regions.
- Dependencies: `GCNSubtarget`, `SIInstrInfo`, CFG traversal utilities, machine pass infrastructure.
- Integration role: entry-function-only scheduling hint pass; it does not alter CFG semantics, just inserts scalar priority control instructions.
- Risks: heuristic ignores loop trip counts/backedges/branch probabilities beyond a simplified reachability model; lowering inside loops is a fallback when edge-splitting structure is unavailable.
- Study notes: the pass is best viewed as CFG-based placement around VMEM-load latency hiding, not as a full scheduler.
