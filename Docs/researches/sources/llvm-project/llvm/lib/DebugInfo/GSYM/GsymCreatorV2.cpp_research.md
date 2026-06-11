# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymCreatorV2.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymCreatorV2.cpp`
- Purpose: version-2 GSYM encoder with an explicit global-data directory and 64-bit address-info offsets.
- Important symbols: `calculateHeaderAndTableSize` and `encode`.
- Dependencies: `HeaderV2`, `GlobalData`, `FileWriter`, `MathExtras::alignTo`, and base creator state.
- Integration role: pre-encodes all `FunctionInfo` into a temporary buffer, computes section directory entries, then emits UUID/address/file/string/function sections in the new layout.
- Risks: string-offset size is hardcoded to `8` for file-table sizing here, so reader/writer expectations must remain aligned. V2’s relative `AddrInfoOffsets` must match reader-side rebasing to the `FunctionInfo` section.
- Study notes: compared to v1, section boundaries are explicit and the function-info payload is emitted in one contiguous buffered write.
