# Research: sources/llvm-project/bolt/include/bolt/Profile/DataReader.h

## Purpose
Defines BOLT's fdata profile reader and in-memory profile data model. It parses branch, basic-sample, and memory-event profiles and assigns them to `BinaryFunction` objects before or after CFG construction.

## Important APIs/Data Structures
`Location`, `BranchInfo`, `FuncBranchData`, `MemInfo`, `FuncMemData`, `BasicSampleInfo`, and `FuncBasicSampleData` model profile records. `DataReader` extends `ProfileReaderBase` and owns name-to-profile maps, function-to-profile maps, parsing buffers, LTO fuzzy-name maps, no-LBR/BAT flags, and event names.

## Control Flow
`parseInput()` opens and buffers the profile, `parse()` or `parseInNoLBRMode()` builds profile maps, preprocessing builds lookup maps, pre-CFG reading assigns memory data, post-CFG reading matches branch/basic-sample data, records branches, converts branch data to annotations, and estimates edges in no-LBR mode.

## Dependencies
Depends on `ProfileReaderBase.h`, LLVM `MemoryBuffer`, `DenseMap`, `StringMap`, `StringSet`, raw streams, BOLT function/symbol data, and optional BAT markers in profile input.

## Integration Points
Used by llvm-bolt to consume fdata and by `DataAggregator` as a base class. It feeds profile-guided passes with block/edge counts, indirect call data, memory events, and event-name metadata.

## Risks
Parsing is format-sensitive, with explicit field separators and line/column diagnostics. Fuzzy LTO name matching can create ambiguous associations. No-LBR mode infers edge counts from samples and is less precise.

## Test/Build Signals
Signals include successful parsing of normal, no-LBR, and BAT profiles; populated function branch/memory/sample maps; accurate diagnostics on malformed fields; and expected `hasLBR()`/`collectedInBoltedBinary()` flags.
