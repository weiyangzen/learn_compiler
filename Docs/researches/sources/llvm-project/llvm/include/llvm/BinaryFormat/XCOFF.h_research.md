# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/XCOFF.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/XCOFF.h`
- Purpose: central constant/enum/API header for AIX XCOFF object semantics, including file layout sizes, flags, relocation types, storage classes, traceback decoding, and helper functions.
- Key symbols: many ABI enums (`MagicNumber`, `FileFlag`, `StorageMappingClass`, `SectionTypeFlags`, `StorageClass`, `RelocationType`, `CFile*`, `SymbolAuxType`), utility masks, `TracebackTable` bit masks/shifts, `CsectProperties`, and string/parameter-decoding helpers.
- Integration/risk/study: ABI-sensitive numeric values mirror system headers and must remain stable; traceback parsing is mask-heavy and easy to misuse; this file is a key dependency for XCOFF object readers, asm printers, and diagnostics.
