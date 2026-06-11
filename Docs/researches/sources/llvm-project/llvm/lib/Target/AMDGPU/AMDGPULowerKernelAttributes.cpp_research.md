# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerKernelAttributes.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerKernelAttributes.cpp`
- Purpose: module/function pass that folds kernel launch metadata and implicit argument loads into constants/range metadata, mainly using `reqd_work_group_size`, `uniform-work-group-size`, and `amdgpu-max-num-workgroups` to simplify dispatch/implicit-arg reads and `get_local_size`-style code.
- Key symbols/deps/integration: `processUse`, `annotateGridSizeLoadWithRangeMD`, `annotateGroupSizeLoadWithRangeMD`, `annotateGridDimsLoadWithRangeMD`, `computeNumGridDims`; depends on `amdgcn_implicitarg_ptr` vs `amdgcn_dispatch_ptr` selection by code object version, `PatternMatch`, `ConstantFoldIntegerCast`, and AMDGPU dispatch packet/implicit-arg field offsets. Risks/study notes: pattern matching is intentionally narrow (`simple` loads, specific offsets, no merged loads), existing stricter range metadata is not merged, and semantic behavior changes depend on attributes being correct.
