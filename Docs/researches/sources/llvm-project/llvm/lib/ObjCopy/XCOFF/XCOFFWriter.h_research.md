# Research: sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFWriter.h

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/XCOFF/XCOFFWriter.h`
- Purpose: declares the XCOFF writer.
- Important symbols: `write()`, staging buffer `Buf`, `FileSize`, and internal finalize/write phases.
- Dependencies/integration: thin serializer over the raw `Object` model.
- Risks/study notes: writer assumes exclusive ownership of final layout decisions already embedded in `Object`; there is no separate layout builder.
