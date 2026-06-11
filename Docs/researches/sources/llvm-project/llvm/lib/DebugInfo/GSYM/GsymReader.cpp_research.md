# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymReader.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymReader.cpp`
- Purpose: version-dispatching GSYM parser plus common lookup/dump utilities.
- Important symbols: `checkMagicAndDetectVersionEndian`, `openFile`, `create`, `parse`, `parseGlobalDataEntries`, `parseAddrOffsets`, `getAddress[Index|InfoOffset]`, `getFunctionInfo*`, `lookup`, `lookupAll`, and multiple `dump` helpers.
- Dependencies: `MemoryBuffer`, `GsymReaderV1/V2`, `Header/HeaderV2`, `GlobalData`, `FunctionInfo`, `MergedFunctionsInfo`, `InlineInfo`, `LineTable`, and `GsymDataExtractor`.
- Integration role: shared runtime reader for both on-disk formats; subclasses supply header/global-data parsing, while this file owns most section validation and address/function lookup behavior.
- Risks: V1/V2 differences are normalized late, so section-directory correctness is critical. Lookup tolerates zero-sized functions specially, which is necessary for Darwin symbols but can complicate range reasoning.
- Study notes: endianness detection is done by comparing magic against `GSYM_MAGIC`/`GSYM_CIGAM`; v2 `AddrInfoOffsets` are rebased by the `FunctionInfo` section offset, while v1 offsets are absolute.
