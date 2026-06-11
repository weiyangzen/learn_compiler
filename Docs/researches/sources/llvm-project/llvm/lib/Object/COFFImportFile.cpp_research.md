# Research: sources/llvm-project/llvm/lib/Object/COFFImportFile.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/Object/COFFImportFile.cpp`
- Purpose: implements COFF short import-file inspection plus construction of import-library members and final `.lib` archives.
- Important symbols: `COFFImportFile::getFileFormatName/getExportName/printSymbolName`; `ObjectFactory` methods creating import descriptor, null descriptor, null thunk, short import, and weak extern objects; `writeImportLibrary` orchestrates exports, ARM64EC dual-mode handling, and archive emission.
- Dependencies/integration: bridges COFF import semantics, archive writing, symbol mangling/demangling helpers, and PE/COFF ABI structs.
- Risks/study notes: highly ABI-sensitive layout code built from raw structs and string tables; ARM64EC logic is especially intricate because it mixes native and EC import entries, export-as naming, and weak aliases.
