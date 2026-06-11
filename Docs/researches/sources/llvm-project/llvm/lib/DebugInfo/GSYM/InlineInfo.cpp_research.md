# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/InlineInfo.cpp

Source group: `group-006325-28a09a7e7e2a`
Grouped report: `Docs/researches/groups/group-006325-28a09a7e7e2a_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/InlineInfo.cpp`
Purpose: encode, decode, stream, and partially query nested inline-call metadata. Important symbols are recursive helpers `getInlineStackHelper`, `skip`, `lookup`, and `decode`, plus `InlineInfo::lookup()` for low-allocation address lookup and `InlineInfo::encode()` for range-relative child serialization. Dependencies include `GsymReader`, `GsymDataExtractor`, range encode/decode helpers, `FileEntry`, and `FileWriter`; integration-wise this is the bridge from raw inline metadata to `SourceLocations`. Risks/study notes: `operator<<` prints `CallLine = II.CallFile`, which is an obvious formatting bug; child chains are sentinel-terminated by an empty-ranges record, so malformed range data can confuse traversal; lookup depends on caller-seeded `SrcLocs.back()` state.
