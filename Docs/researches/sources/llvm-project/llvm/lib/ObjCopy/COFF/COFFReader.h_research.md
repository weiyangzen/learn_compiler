# Research: sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFReader.h

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFReader.h`
- Purpose: declares the COFF reader façade.
- Important symbols: `COFFReader`, constructor from `COFFObjectFile`, `create()`.
- Dependencies/integration: internal helpers split executable headers, sections, symbols, and target-fixup passes.
- Risks/study notes: simple interface; implementation complexity is in `COFFReader.cpp`.
