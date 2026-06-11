# Research: sources/llvm-project/llvm/include/llvm/Object/COFFImportFile.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/COFFImportFile.h`
- Purpose: models COFF “short import” files, the synthetic import-library members that carry DLL import symbol names instead of full object contents.
- Important symbols: `COFFImportFile` subclasses `SymbolicFile`, provides trivial symbol iteration based on synthetic indices (`ImpSymbol`, `ThunkSymbol`, `ECAuxSymbol`, `ECThunkSymbol`), and exposes `getCOFFImportHeader()`, `getMachine()`, `getExportName()`. `COFFShortExport` is the in-memory description used to synthesize import libraries.
- Dependencies: pulls in `COFF.h` for `coff_import_header` and machine helpers, `IR/Mangler.h` for naming/mangling expectations, and `SymbolicFile`/`ObjectFile` infrastructure.
- Integration role: bridges linker/export processing to import library emission via `writeImportLibrary(...)`, including ARM64EC hybrid cases through `NativeExports`.
- Risks: symbol count/end iterator logic depends on `isData()` and ARM64EC machine detection; `COFFShortExport` equality ignores some fields (`SymbolName`, `ImportName`, `ExportAs`, `Constant`), so it is only a partial semantic comparison.
- Study notes: distinguish three layers here: short-import file reader, `COFFShortExport` export description, and `writeImportLibrary` producer API.
