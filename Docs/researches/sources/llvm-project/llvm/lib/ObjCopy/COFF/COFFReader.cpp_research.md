# Research: sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFReader.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/COFF/COFFReader.cpp`
- Purpose: deserializes a `COFFObjectFile` into the mutable `coff::Object` model.
- Important symbols: `readExecutableHeaders`, `readSections`, `readSymbols`, `setSymbolTargets`, `create`.
- Dependencies/integration: consumes LLVM COFF object APIs, understands both normal and bigobj symbol layouts, and rewrites section/symbol references into unique-ID form.
- Risks/study notes: file-symbol aux data and bigobj aux-symbol padding are handled specially. Weak symbol targets and relocations are converted from raw symbol-table indexes after the full symbol list is built.
