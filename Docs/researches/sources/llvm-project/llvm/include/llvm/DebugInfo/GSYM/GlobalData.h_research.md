# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GlobalData.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GlobalData.h`
Introduces the extensible V2+ section table model for GSYM. `GlobalInfoType` enumerates logical sections (`AddrOffsets`, `AddrInfoOffsets`, `StringTable`, `FileTable`, `FunctionInfo`, `UUID`), and `GlobalData` stores `(Type, FileOffset, FileSize)` with `encode`/`decode`. It depends on `FileWriter`, `GsymDataExtractor`, `Error`, and `StringRef`; integration role is version-2 file layout indirection so sections can live at arbitrary offsets. Risks/study notes: this is the boundary between fixed header metadata and relocatable section contents, so missing or malformed entries will break parsing of the whole file.
