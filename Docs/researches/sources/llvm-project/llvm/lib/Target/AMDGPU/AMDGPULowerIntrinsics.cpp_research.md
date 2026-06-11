# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerIntrinsics.cpp

Source group: `group-006437-b75d5ce81609`
Grouped report: `Docs/researches/groups/group-006437-b75d5ce81609_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerIntrinsics.cpp`

- Purpose: lowers a small set of AMDGPU intrinsics that would otherwise need duplicate SelectionDAG and GlobalISel handling, currently focused on barrier intrinsics.
- Important symbols: `AMDGPULowerIntrinsicsImpl::run`, `visitBarrier`, helper `forEachCall`, legacy/new pass wrappers. Handled intrinsics are `amdgcn_s_barrier`, split barrier signal/wait variants, and `amdgcn_s_cluster_barrier`.
- Dependencies: `AMDGPUTargetMachine`, `GCNSubtarget`, `IRBuilder`, `IntrinsicsAMDGPU`, and `SplitBlockAndInsertIfThen` from basic block utilities.
- Integration role: canonicalizes higher-level barrier intrinsics into lower-level split barrier forms or `wave_barrier` based on subtarget capabilities and workgroup shape, reducing backend-specific handling later.
- Risks: logic is specialized and barrier-only; some paths assume constant barrier IDs; single-wavefront workgroup optimization is gated on optimization level and subtarget analysis, so behavior differs between `-O0` and optimized builds; cluster barrier lowering injects control flow, not just instruction substitution.
- Study notes: the key decision split is “workgroup-scope barrier with single-wave workgroup” versus “real split-barrier lowering.” Read `visitBarrier` top-to-bottom; it encodes the full policy.
