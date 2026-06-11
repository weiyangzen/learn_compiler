# Research: sources/llvm-project/clang/test/DebugInfo/Generic/versioned-language.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/versioned-language.c`
Purpose: tests DWARFv6 `sourceLanguageName` / `sourceLanguageVersion` emission for C standards, while DWARFv5 omits them. Important config is `-dwarf-version=6` with `-std=c89/c99/c17/c23/c2y`. Integration is new CU metadata fields for language versioning; risk is future standards/version-number updates.
