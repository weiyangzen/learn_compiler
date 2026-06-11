# Research: sources/llvm-project/llvm/lib/ProfileData/IndexedMemProfData.cpp

Source group: `group-006375-ec2d7184ddd6`
Grouped report: `Docs/researches/groups/group-006375-ec2d7184ddd6_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/IndexedMemProfData.cpp`
Purpose: implements indexed MemProf serialization/deserialization for versions 2, 3, and 4, including frames, call stacks, records, optional data-access profiles, and summaries.

- Important symbols: `writeMemProfSchema`; `writeMemProfRecords`, `writeMemProfFrames`, `writeMemProfFrameArray`, `writeMemProfCallStacks`, and `writeMemProfCallStackArray`; versioned frontends `writeMemProfV2`, `writeMemProfV3`, `writeMemProfV4`, and dispatcher `writeMemProf`.
- Format evolution: v2 stores on-disk hash tables for records/frames/call stacks; v3 switches to radix-tree-based call-stack storage plus linear frame/call-stack IDs for denser lookup; v4 adds `DataAccessProfData` and `MemProfSummary` offsets/payloads.
- Layout management: writers reserve header fields, emit payloads/tables, then backpatch offsets with `ProfOStream::patch`; memory-heavy input `MapVector`s are explicitly `clear()`ed once their serialized form is emitted.
- Reader side: `IndexedMemProfReader::deserializeV2`, `deserializeRadixTreeBased`, and `deserialize` interpret the version header, reconstruct schema/table readers, set frame/callstack bases, size the radix tree, and optionally deserialize data-access profiles plus build summary data from them.
- Dependencies/integration: tightly coupled to `InstrProf`, `MemProf`, `MemProfRadixTree`, `OnDiskHashTable`, and `DataAccessProf`; this is the wire-format implementation behind indexed MemProf profile files.
- Risks/study notes: version-specific headers must match exactly; v3/v4 depend on consistent frame-histogram-driven ordering for linear IDs; v4 only treats data-access payload as present when its offset is after the record table; many structural invariants are assert-based rather than recoverable errors, so malformed inputs are better handled at a higher validation layer.
