# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPTNote.h

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPTNote.h`
Purpose: defines AMDGPU ELF PT_NOTE naming constants.

Important symbols/configuration:
- `AMDGPU::ElfNote::SectionName = ".note"`.
- `NoteNameV2 = "AMD"`, `NoteNameV3 = "AMDGPU"`.

Dependencies/integration:
- Pure constant header; intended for AMDGPU ELF note emission/parsing code elsewhere.

Risks:
- No enum typing or version wrapper here; callers must select the right note name convention themselves.

Study notes:
- Very small ABI-facing file: string changes would affect note naming compatibility.
