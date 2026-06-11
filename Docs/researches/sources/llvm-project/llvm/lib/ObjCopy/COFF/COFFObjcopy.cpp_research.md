# Research: sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFObjcopy.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFObjcopy.cpp`
- Purpose: performs COFF/PE-specific objcopy transformations on the in-memory `coff::Object`.
- Important symbols: `handleArgs`, `addSection`, `addGnuDebugLink`, `flagsToCharacteristics`, `dumpSection`, `executeObjcopyOnBinary`.
- Dependencies/integration: coordinates `CommonConfig`, `COFFConfig`, `COFFReader`, `COFFWriter`, PE/COFF constants, CRC for `.gnu_debuglink`, and section/symbol mutation APIs on `Object`.
- Risks/study notes: contains much of COFF policy surface: section removal/truncation, symbol stripping rules, section-flag translation, subsystem rewrites. Behavior differs between `--only-section` and `--only-keep-debug`. Relocation-referenced symbol stripping is guarded as an error.
