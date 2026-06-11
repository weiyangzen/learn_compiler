# Research: sources/llvm-project/llvm/lib/Object/SFrameParser.cpp

Source group: `group-006369-c404fb053aeb`
Grouped report: `Docs/researches/groups/group-006369-c404fb053aeb_research.md`

## `sources/llvm-project/llvm/lib/Object/SFrameParser.cpp`
- Purpose: endian-parameterized parser for SFrame unwind data with safe slicing, FDE/FRE traversal, and ABI-facing offset helpers.
- Important symbols: `getDataSlice*` helpers, `SFrameParser<E>::create`, `getAuxHeader`, `fdes`, `fres`, `FallibleFREIterator::inc`, `getAbsoluteStartAddress`, `getCFAOffset`, `getRAOffset`, `getFPOffset`, `getExtraOffsets`.
- Dependencies/integration: consumes `BinaryFormat/SFrame.h` structures directly from byte spans and returns `Expected`/`Error`; explicitly instantiates big- and little-endian parsers.
- Risks: only `sframe::Version::V2` is accepted; parsing relies on reinterpretation of raw bytes into packed structs; offset interpretation is explicitly ABI-specific and may need changes for new ABIs.
