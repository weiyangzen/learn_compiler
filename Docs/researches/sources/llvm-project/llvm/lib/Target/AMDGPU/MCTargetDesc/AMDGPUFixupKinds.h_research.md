# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUFixupKinds.h

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUFixupKinds.h`
- Purpose: declares AMDGPU-specific MC fixup kinds.
- Important symbols/config:
  - `AMDGPU::fixup_si_sopp_br` for 16-bit PC-relative SOPP branch fixups.
  - `LastTargetFixupKind` / `NumTargetFixupKinds` bookkeeping.
- Dependencies: `llvm/MC/MCFixup.h`.
- Integration role: shared enum contract across parser/code emitter/asm backend/object writer.
- Risks: adding new fixups requires synchronized updates across all MC components.
- Study notes: only one target-specific fixup is visible in this subset, emphasizing that most AMDGPU relocation handling uses generic data fixups plus custom specifiers.
