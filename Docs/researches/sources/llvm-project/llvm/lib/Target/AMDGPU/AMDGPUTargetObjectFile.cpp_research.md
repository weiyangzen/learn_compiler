# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetObjectFile.cpp

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetObjectFile.cpp`
- **Purpose:** AMDGPU ELF section-placement customizations.
- **Important symbols/configuration:** `SelectSectionForGlobal()` redirects readonly globals into `TextSection` when `AMDGPU::isReadOnlySegment(GO)` and the triple requires constants in text. `getExplicitSectionGlobal()` reclassifies `.AMDGPU.comment.*` sections as metadata.
- **Dependencies:** Uses `AMDGPUBaseInfo` helpers plus `TargetLoweringObjectFileELF`.
- **Integration role:** Affects emitted ELF layout and section semantics for constants and explicit AMDGPU metadata sections.
- **Risks:** Section selection is narrow and target-triple dependent; changes here can affect linker/tooling expectations for readonly data and AMDGPU metadata.
- **Study notes:** This file is intentionally small; the interesting policy lives in `AMDGPUBaseInfo` predicates it calls.
