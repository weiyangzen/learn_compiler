# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYFixupKinds.h

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYFixupKinds.h`
- Purpose: declares target-specific fixup kind IDs.
- Important symbols/configuration: enumerates absolute, PC-relative, GOT/PLT, literal-pool, and data-offset fixups such as `fixup_csky_pcrel_imm16_scale2`, `fixup_csky_pcrel_uimm7_scale4`, `fixup_csky_doffset_imm18_scale4`, plus `NumTargetFixupKinds`.
- Dependencies: `MCFixup.h`.
- Integration role: shared enum namespace used by TableGen encoders, asm backend fixup handling, and ELF relocation writer.
- Risks: ordering matters because the asm backend asserts its fixup-info table size equals `NumTargetFixupKinds`.
- Study notes: treat this as the canonical relocation/fixup inventory for the target.
