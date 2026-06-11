# Research: sources/llvm-project/llvm/include/llvm/Frontend/Debug/Options.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/Debug/Options.h`
- Purpose: shared frontend enums for debug-info emission policy.
- Important enums: `DebugInfoFormat` (`DIF_DWARF`, `DIF_CodeView`), `DebugInfoKind` (from `NoDebugInfo` through `UnusedTypeInfo`), and `DebugTemplateNamesKind` (`Full`, `Simple`, `Mangled`).
- Integration role: intended to be shared by frontends like clang/flang when selecting backend debug emission behavior.
- Study notes: comments document semantic gradations between “location tracking only”, “directives only”, line-table-only, reduced-size debug, full debug, and unused-type retention. This file is purely declarative.
