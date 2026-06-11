# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymCreatorV1.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymCreatorV1.cpp`
- Purpose: version-1 GSYM encoder using the original fixed-layout format.
- Important symbols: `calculateHeaderAndTableSize` and `encode`.
- Dependencies: `Header`, `FileWriter`, `FunctionInfo` encoding, and the base `GsymCreator` state.
- Integration role: writes `[Header][AddrOffsets][AddrInfoOffsets][FileTable][StringTable][FunctionInfo...]`, with `AddrInfoOffsets` backpatched after function encoding.
- Risks: v1 uses 32-bit `StrtabOffset`, `StrtabSize`, and address-info offsets, so large outputs fail explicitly. Layout correctness depends on exact alignment and fixup offsets.
- Study notes: string-offset size is taken from the creator before file-table/function-info emission.
