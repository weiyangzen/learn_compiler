# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUAsmBackend.cpp

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUAsmBackend.cpp`
- Purpose: implements the MC assembler backend for AMDGPU ELF output: instruction relaxation, fixup application, nop emission, and object-writer selection.
- Important symbols/config:
  - `AMDGPUAsmBackend` overrides `applyFixup`, `fixupNeedsRelaxationAdvanced`, `relaxInstruction`, `mayNeedRelaxation`, `writeNopData`, `getFixupKind`, `getFixupKindInfo`.
  - Relaxation is focused on SOPP branches and the `FeatureOffset3fBug` workaround.
  - `adjustFixupValue()` encodes `fixup_si_sopp_br` as branch displacement in instruction units and reports overflow.
  - `ELFAMDGPUAsmBackend` chooses ELF OSABI (`AMDHSA`, `AMDPAL`, `Mesa3D`) and whether relocations carry addends.
- Dependencies: MC assembler/object writer APIs, `AMDGPUFixupKinds`, ELF relocation tables, `AMDGPU::getSOPPWithRelaxation`, target triple/feature checks.
- Integration role: final MC-layer backend between assembled instructions/fixups and ELF object emission.
- Risks:
  - Branch relaxation/workaround logic is hardware-bug-specific; wrong displacement math or feature gating will misassemble control flow.
  - `applyFixup()` ORs bytes into encoded data, so callers must ensure fields are pre-zeroed appropriately.
- Study notes: pair with `AMDGPUELFObjectWriter.cpp` and `AMDGPUFixupKinds.h`; together they define how symbolic references become relocations or patched bits.
