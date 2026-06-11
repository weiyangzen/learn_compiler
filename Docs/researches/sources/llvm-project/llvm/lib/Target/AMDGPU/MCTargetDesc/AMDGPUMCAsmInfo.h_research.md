# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCAsmInfo.h

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCAsmInfo.h`
- Purpose: declares `AMDGPUMCAsmInfo`, the ELF assembly-info specialization for AMDGPU.
- Important symbols/config:
  - Constructor `AMDGPUMCAsmInfo(const Triple&, const MCTargetOptions&)`
  - Overrides `shouldOmitSectionDirective` and `getMaxInstLength`
- Dependencies: `MCAsmInfoELF`.
- Integration role: header boundary for assembler-info instantiation during target setup.
- Risks: minimal in isolation.
- Study notes: comments highlight a general MC caveat about `InternalSymbolPrefix`, though this class does not override it here.
