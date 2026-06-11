# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSubtarget.cpp

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSubtarget.cpp`
- Purpose: implements many AMDGPU subtarget policy queries used across codegen: occupancy, workgroup sizing, waves-per-EU, kernel argument sizing, metadata synthesis, and misc ABI helpers.
- Occupancy/workgroup logic: `getMaxLocalMemSizeWithWaveCount`, `getOccupancyWithWorkGroupSizes`, `getFlatWorkGroupSizes`, `getEffectiveWavesPerEU`, and related helpers reconcile requested attributes with hardware limits, LDS size, and workgroup-size ranges.
- ABI/metadata utilities: `getImplicitArgNumBytes`, `getExplicitKernArgSize`, `getKernArgSegmentSize`, `getExplicitKernelArgOffset`, and `makeLIDRangeMetadata` determine kernel argument layout and attach range metadata to workitem-id/local-size queries.
- Execution-property queries: `isSingleWavefrontWorkgroup`, `hasWavefrontsEvenlySplittingXDim`, `isMesaKernel`, `getMaxWorkitemID`, `isSingleLaneExecution`, `getAMDGPUDwarfFlavour`, and static `get` overloads for dispatching between `GCNSubtarget` and `R600Subtarget`.
- Important visible policy details:
  - invalid flat-work-group or waves-per-EU attributes fall back to defaults;
  - implicit arg bytes default to 256 for HSA code object v5+, else 56, unless Mesa or a function attr overrides;
  - `amdgpu-no-implicitarg-ptr` suppresses implicit-arg segment allocation entirely.
- Dependencies: AMDGPU attribute helpers, `SIMachineFunctionInfo`, target-machine/subtarget hierarchy, IR metadata builders, intrinsics enums.
- Integration role: central policy object consulted by many lowering/analysis passes; these routines encode target ABI and occupancy constraints rather than local pass heuristics.
- Risks: several routines use approximations or nuanced occupancy math; attribute parsing silently falls back to defaults on invalid requests, which is safe but easy to miss when debugging behavior.
- Study notes: this file is a backend policy hub. For any pass reasoning about LDS, waves, workgroup size, or kernarg layout, check here first.
