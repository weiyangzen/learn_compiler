# Research: sources/llvm-project/llvm/include/llvm/XRay/FDRTraceWriter.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/FDRTraceWriter.h`
- Purpose: `RecordVisitor` that serializes FDR record objects back into binary FDR trace format.
- Important symbols: `FDRTraceWriter`, constructor `(raw_ostream&, XRayFileHeader)`, visitor overloads, internal endian `Writer`.
- Dependencies/config: depends on endian stream support and XRay header/record types.
- Integration role: inverse of decoding/initialization utilities; useful for tests and synthetic trace generation.
- Risks: comments explicitly say no validation is performed, so invalid record sequences can be written.
- Study notes: good complement to `FDRLogBuilder` when round-tripping tests need a real binary stream.
