# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUELFObjectWriter.cpp

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUELFObjectWriter.cpp`
- Purpose: maps AMDGPU MC fixups/expressions to concrete ELF relocation types.
- Important symbols/config:
  - `AMDGPUELFObjectWriter` subclasses `MCELFObjectTargetWriter`.
  - `getRelocType()` handles:
    - special scratch symbols `SCRATCH_RSRC_DWORD0/1`
    - `AMDGPUMCExpr` specifiers such as `S_GOTPCREL`, `S_REL32_LO`, `S_ABS64`
    - generic `FK_Data_4`, `FK_Data_8`, `FK_SecRel_4`
    - target-specific `fixup_si_sopp_br` -> `R_AMDGPU_REL16` with undefined-label diagnostics.
- Dependencies: `AMDGPUMCExpr`, `AMDGPUFixupKinds`, MC ELF writer APIs, AMDGPU ELF relocation enums.
- Integration role: the relocation policy companion to the assembler backend; it decides ABI-visible relocation records in produced objects.
- Risks:
  - Relocation correctness depends on specifier/fixup alignment with parser/emitter conventions.
  - The scratch-resource symbol special case is hard-coded and ABI-sensitive.
- Study notes: useful for understanding how AMDGPU’s custom `@lo/@hi/gotpcrel` syntax survives into ELF.
