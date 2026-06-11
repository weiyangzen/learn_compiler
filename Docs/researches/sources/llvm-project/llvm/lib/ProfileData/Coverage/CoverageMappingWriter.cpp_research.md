# Research: sources/llvm-project/llvm/lib/ProfileData/Coverage/CoverageMappingWriter.cpp

Source group: `group-006375-ec2d7184ddd6`
Grouped report: `Docs/researches/groups/group-006375-ec2d7184ddd6_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/Coverage/CoverageMappingWriter.cpp`
Purpose: serializes filenames, counters/expressions, regions, and test-only coverage bundles back into LLVM’s coverage mapping format.

- Important symbols: `CoverageFilenamesSectionWriter::write` emits filename tables with optional zlib compression; `CounterExpressionsMinimizer` keeps only expressions actually referenced by emitted regions and remaps expression IDs.
- Encoding rules: `encodeCounter` packs counter kind plus expression op into tag bits; `CoverageMappingWriter::write` sorts regions deterministically, emits virtual-file mapping, minimized expressions, then region subarrays grouped by `FileID`.
- Region serialization: `CoverageMappingWriter::write` has distinct encodings for `CodeRegion`, `GapRegion`, `ExpansionRegion`, `SkippedRegion`, `BranchRegion`, `MCDCBranchRegion`, and `MCDCDecisionRegion`, including the packed expansion bit and MC/DC parameter payloads.
- Testing support: `TestingFormatWriter::write` emits the special in-memory test container with magic, version, profile-name blob, aligned coverage mapping data, and aligned coverage-record data.
- Dependencies/integration: symmetric counterpart to `CoverageMappingReader.cpp`; relies on `InstrProf` globals such as `DoInstrProfNameCompression`, zlib availability, and LEB128 helpers.
- Risks/study notes: writer correctness depends on sort order and the invariant that every `FileID` has at least one region; `ExpansionRegion` requires zero count and packs `ExpandedFileID` into tag bits; MC/DC parameter emptiness is only assert-checked; this code is a good place to study the exact wire format.
