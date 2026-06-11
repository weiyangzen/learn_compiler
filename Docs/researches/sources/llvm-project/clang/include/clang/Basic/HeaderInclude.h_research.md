# Research: sources/llvm-project/clang/include/clang/Basic/HeaderInclude.h

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/HeaderInclude.h`
- Purpose: declares enums and string conversions for header-include reporting output modes.
- Important symbols: `HeaderIncludeFormatKind` (`None`, `Textual`, `JSON`) and `HeaderIncludeFilteringKind` (`None`, `Only_Direct_System`, `Direct_Per_File`). Conversion helpers map between enum values and CLI/user strings.
- Dependencies: LLVM `StringSwitch` and `llvm_unreachable`.
- Integration role: shared config vocabulary for tooling or frontend options that emit included-header information.
- Risks: `headerIncludeFormatKindToString` treats `HIFMT_None` as unreachable, unlike filtering where `none` is a valid printable state; callers must not stringify `HIFMT_None`. Parsing helpers silently default to “none”/false on unknown inputs.
- Study notes: this file is straightforward but encodes user-facing option spellings, so string changes are compatibility-sensitive.
