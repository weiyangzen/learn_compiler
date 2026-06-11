# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYAsmBackend.h

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYAsmBackend.h`
- Purpose: declaration of the CSKY assembler backend.
- Important symbols/configuration: exposes overrides for fixup evaluation/application, relaxation checks, nop writing, and object-writer creation.
- Dependencies: `MCAsmBackend`, subtarget info, fixup kinds.
- Integration role: declares the MC-layer policy surface implemented in the `.cpp`.
- Risks: constructor ignores both `STI` and `MCTargetOptions` except for setting little-endian mode; any future backend behavior that should depend on them must be wired explicitly.
- Study notes: use this header to see the exact MC hook set the target customizes.
