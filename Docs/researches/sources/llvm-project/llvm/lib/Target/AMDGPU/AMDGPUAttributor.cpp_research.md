# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAttributor.cpp

Source group: `group-006430-4706f0cf7aa0`
Grouped report: `Docs/researches/groups/group-006430-4706f0cf7aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAttributor.cpp`
- Purpose: AMDGPU-specific Attributor integration that infers/propagates AMDGPU function attributes and resource-related properties across the call graph.
- Important symbols/config:
  - Global knob: `IndirectCallSpecializationThreshold`.
  - Implicit-input machinery: `intrinsicToAttrMask`, enums/masks built from `AMDGPUAttributes.def`, `AMDGPUInformationCache`, `AAAMDAttributesFunction`.
  - Other attributes: `AAUniformWorkGroupSize`, `AAAMDFlatWorkGroupSize`, `AAAMDMaxNumWorkgroups`, `AAAMDWavesPerEU`, `AAAMDGPUMinAGPRAlloc`, `AAAMDGPUClusterDims`.
  - Driver: `runImpl`, `AMDGPUAttributorPass::run`, `AMDGPUAttributorCGSCCPass::run`.
- Dependencies: LLVM Attributor framework, `GCNSubtarget`, `AMDGPUTargetMachine`, AMDGPU/R600 intrinsics, pointer-info analyses, call-edge analysis, target attributes/helpers.
- Integration role: target-specific deduction/manifester layer. It turns use-patterns, call-graph propagation, constant inspection, and subtarget capabilities into concrete function attributes that later backend stages consume.
- Risks:
  - Unknown callees/non-`nocallback` intrinsics often force pessimistic fixpoints.
  - Code object version and aperture-register availability materially change implicit-input requirements.
  - Sanitizer attributes override otherwise-inferable “no implicit input” conclusions.
  - Constant-expression scanning for addrspace casts/DS globals is subtle and easy to regress.
- Study notes: the key pattern is `initialize` -> `updateImpl` -> `manifest` per abstract attribute. `AMDGPUInformationCache` is the central AMDGPU-specific fact source.
