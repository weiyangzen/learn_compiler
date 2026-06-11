# Research: sources/llvm-project/llvm/lib/MC/MCPseudoProbe.cpp

Source group: `group-006361-ac14457673cb`
Grouped report: `Docs/researches/groups/group-006361-ac14457673cb_research.md`

## `sources/llvm-project/llvm/lib/MC/MCPseudoProbe.cpp`
- Purpose: emits and decodes pseudo-probe metadata used for profiling/inline context reconstruction, including per-function probe groups, inline trees, sentinel probes for split functions, and descriptor tables mapping GUIDs to function names/hashes.
- Important symbols:
  - `MCPseudoProbe::emit`: encodes one probe as ULEB/SLEB fields plus either address delta or sentinel GUID.
  - `MCPseudoProbeInlineTree::addPseudoProbe` / `emit`: organizes probes by inline path and serializes nested inlinee groups.
  - `MCPseudoProbeSections::emit` and `MCPseudoProbeTable::emit`: drive final section emission, sorted by section ordinal and mapped through `MCObjectFileInfo`.
  - `MCPseudoProbeDecoder`: low-level decoder with `readUnencodedNumber`, `readUnsignedNumber`, `readSignedNumber`, `buildGUID2FuncDescMap`, `countRecords`, and `buildAddress2ProbeMap`.
- Dependencies/integration:
  - Uses `MCObjectStreamer`, `MCAssembler`, `MCContext`, `MCExpr`, `MCSymbol`, `MCObjectFileInfo`, plus `IR/PseudoProbe.h` definitions and LEB128/endian utilities.
  - Emission relies on symbol diffs (`buildSymbolDiff`) and fragment-level LEB relocations when deltas are not absolute.
  - Decoding builds both GUID metadata and an address-indexed probe map for later lookup/printing.
- Notable behavior/configuration:
  - Probe records pack type, attributes, and “address delta vs absolute/sentinel” into a single byte.
  - Top-level groups may synthesize a sentinel probe when a split function body needs to point back to its real function GUID.
  - Descriptor decoding preserves mmapped string storage when requested; otherwise it copies names into an allocator.
  - Duplicate GUIDs with mismatching hashes only produce warnings, not hard errors.
- Risks/study notes:
  - Decoder error reporting is intentionally weak here: truncated/malformed input generally returns default `std::error_code()` with little context.
  - `buildAddress2ProbeMap<true>` returns `bool` but the caller uses it as an integer increment for top-level child indexing; valid but subtle.
  - Address decoding has compatibility heuristics (`EncodingIsAddrBased`) that switch interpretation based on first observed records, so mixed or malformed encodings are easy to misread.
  - Best study path: follow `MCPseudoProbeSections::emit` for write-side format, then `countRecords` and `buildAddress2ProbeMap` for the exact read-side mirror.
