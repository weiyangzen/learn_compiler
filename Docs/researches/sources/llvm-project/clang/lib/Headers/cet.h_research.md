# Research: sources/llvm-project/clang/lib/Headers/cet.h

Source group: `group-004932-d22039b9d641`
Grouped report: `Docs/researches/groups/group-004932-d22039b9d641_research.md`

## `sources/llvm-project/clang/lib/Headers/cet.h`
- Purpose: assembler-oriented support for Intel CET metadata, especially ENDBR emission and ELF `.note.gnu.property` marking.
- Important symbols/configuration: active only under `__ASSEMBLER__`; `_CET_ENDBR` expands to `endbr64`, `endbr32`, or empty depending on `__CET__` bit 0 and pointer width; emits GNU property note with `GNU_PROPERTY_X86_FEATURE_1_AND` and `__CET__` payload.
- Dependencies/integration: integrates at assembly source level, not C/C++; depends on assembler conditionals, ELF note sections, and the convention that `__CET__` encodes enabled CET features.
- Risks/study notes: this file silently does nothing unless included from assembly with `__CET__` defined; alignment and note layout are ABI-relevant, so small changes here would affect linker/loader feature discovery.
