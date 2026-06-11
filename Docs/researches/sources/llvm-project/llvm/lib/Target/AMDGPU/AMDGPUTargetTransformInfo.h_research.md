# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetTransformInfo.h

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetTransformInfo.h`
- **Purpose:** Declares AMDGPU-specific TTI implementations and their override surface.
- **Important symbols/configuration:** `AMDGPUTTIImpl` handles common unroll/peel/memintrinsic thresholds; `GCNTTIImpl` declares the large GCN cost/uniformity API surface, including divergence checks, vector/memory cost modeling, inlining controls, intrinsic simplification hooks, and LSR preferences.
- **Dependencies:** Builds on `BasicTTIImplBase`, AMDGPU address-space definitions, and forward declarations for inliner/InstCombine-related types.
- **Integration role:** Header contract used by `GCNTargetMachine::getTargetTransformInfo`.
- **Risks:** Large override surface means backend behavior is spread across many generic LLVM optimization queries; interface drift against the implementation would be costly.
- **Study notes:** Good checklist for what the `.cpp` customizes: vectorization, unrolling, divergence, inlining, memory ops, shuffles, and address-space reasoning.
