# Research: sources/llvm-project/llvm/lib/MC/MCAssembler.cpp

Source group: `group-006356-7faeb641402f`
Grouped report: `Docs/researches/groups/group-006356-7faeb641402f_research.md`

## `sources/llvm-project/llvm/lib/MC/MCAssembler.cpp`
- Purpose: assembler-layout and fixup engine for object emission. It owns section/symbol registration, symbol-offset evaluation, fragment sizing/writing, iterative layout/relaxation, `.reloc` grouping, fixup evaluation/application, and final object-writer handoff.
- Dependencies/integration: coordinates `MCAsmBackend`, `MCCodeEmitter`, `MCObjectWriter`, `MCExpr`/`MCValue`, and all `MCFragment` kinds. `layout`, `relaxOnce`, and `writeSectionData` are the core pipeline from abstract fragments to fully fixed-up bytes.
- Risks/study notes: many correctness-sensitive paths are here: PC-relative evaluation with `Stretch`, relaxation convergence, BSS validation, fallback absolute-symbol evaluation, and fragment-kind-specific sizing/writing. Several comments note truncation and target quirks; this is the main place to study relocation resolution and fragment relaxation semantics.
