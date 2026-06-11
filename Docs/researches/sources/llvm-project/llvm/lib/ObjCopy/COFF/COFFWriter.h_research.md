# Research: sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFWriter.h

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFWriter.h`
- Purpose: declares the COFF serializer and its staging helpers.
- Important symbols: `COFFWriter`, `write()`, private finalize/layout/write helpers, `StrTabBuilder`.
- Dependencies/integration: writer owns output assembly but mutates the passed `Object` during finalization.
- Risks/study notes: caller should treat `Object` as finalized/consumed after writing because raw indices and section numbers are rewritten in place.
