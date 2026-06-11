# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/FunctionInfo.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/FunctionInfo.cpp`
- Purpose: encodes, decodes, caches, and query-evaluates the per-function payload in GSYM.
- Important symbols: `InfoType` enum, `FunctionInfo::{decode,cacheEncoding,encode,lookup}`, and the stream operator.
- Dependencies: `FileWriter`, `GsymDataExtractor`, `GsymReader`, `LineTable`, `InlineInfo`, `MergedFunctionsInfo`, and `CallSiteInfoCollection`.
- Integration role: central GSYM record format; optional chunks are multiplexed as typed length-prefixed records terminated by `EndOfList`.
- Risks: decode/lookup must stay in lockstep with `InfoType` numbering and chunk layout. `lookup` is optimized and less diagnostic than `decode`, so corruption may surface as generic truncation/invalid errors.
- Study notes: `cacheEncoding` precomputes native-endian bytes for segmentation, and `lookup` can also surface call-site regexes when lookup address matches a stored relative return offset.
