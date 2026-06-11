# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/ObjectFileTransformer.cpp

Source group: `group-006325-28a09a7e7e2a`
Grouped report: `Docs/researches/groups/group-006325-28a09a7e7e2a_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/ObjectFileTransformer.cpp`
Purpose: lift symbol/build-id information from object files into a `GsymCreator`. Important symbols are `getUUID()` for Mach-O UUIDs or ELF `.note.gnu.build-id`, and `ObjectFileTransformer::convert()`, which filters symbol-table entries to valid text `ST_Function`s, strips Mach-O leading underscores, and appends `FunctionInfo` objects. Dependencies are LLVM object-file classes (`MachOObjectFile`, `ELFObjectFileBase`, `SymbolRef`, `ELFSymbolRef`), `DataExtractor`, `GsymCreator`, and `OutputAggregator`; integration-wise this is the ingestion path from binaries into GSYM generation. Risks/study notes: GNU note parsing is minimal and ignores malformed-note diagnostics beyond skipping sections; Mach-O function sizes are recorded as zero by design here.
