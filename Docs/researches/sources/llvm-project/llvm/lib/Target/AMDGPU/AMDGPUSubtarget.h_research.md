# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSubtarget.h

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSubtarget.h`
- Purpose: declares the abstract AMDGPU base subtarget interface shared by GCN and R600 families.
- Important API groups:
  - workgroup/occupancy/waves APIs (`getFlatWorkGroupSizes`, `getWavesPerEU`, `getOccupancyWithWorkGroupSizes`, etc.);
  - OS/ABI helpers (`isAmdHsaOS`, `isMesaKernel`, implicit/explicit kernel arg sizing);
  - hardware/property getters (`getWavefrontSize`, LDS sizes, EUs/CU, feature getters from TableGen);
  - abstract target hooks (`getMaxWorkGroupsPerCU`, `getMin/MaxFlatWorkGroupSize`, `getWavesPerEUForWorkGroup`, `getMinWavesPerEU`).
- Important state: `TargetTriple`, hardware capability booleans, CU/EU counts, LDS sizes, wavefront log2, flat offset width.
- Integration role: common contract consumed broadly across AMDGPU backend analyses, lowering, and scheduling.
- Risks: comments expose subtle semantics, e.g. total LDS vs per-workgroup addressable LDS in WGP mode; callers must choose the right API. There is also a visible parameter typo `REquiresUniformYZ` in the declaration comment/signature area, but semantics are still clear.
- Study notes: the header is the best map of what the backend expects “subtarget policy” to answer, while `.cpp` shows the default/base implementations.
