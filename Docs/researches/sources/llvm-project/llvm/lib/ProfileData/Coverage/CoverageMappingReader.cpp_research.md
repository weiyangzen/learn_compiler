# Research: sources/llvm-project/llvm/lib/ProfileData/Coverage/CoverageMappingReader.cpp

Source group: `group-006375-ec2d7184ddd6`
Grouped report: `Docs/researches/groups/group-006375-ec2d7184ddd6_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/Coverage/CoverageMappingReader.cpp`
Purpose: parses serialized coverage mapping data from raw buffers, testing blobs, object files, archives, and universal binaries into `CoverageMappingRecord`s.

- Important symbols: `RawCoverageReader` provides ULEB128/size/string primitives; `RawCoverageFilenamesReader` decodes filename tables, optionally zlib-decompresses them, and resolves relative paths against `CompilationDir`/embedded CWD for newer formats.
- Mapping decode: `RawCoverageMappingReader::decodeCounter`, `readMappingRegionsSubArray`, and `read` parse expressions, region kinds, branch/MC/DC payloads, source ranges, and then propagate counters into `ExpansionRegion`s by repeated passes.
- Function-record decode: `CovMapFuncRecordReader` and `VersionedCovMapFuncRecordReader` abstract format-version differences, deduplicate ODR-like duplicate function records by function name ref, and replace dummy mappings with real ones when both exist.
- Binary ingestion: `lookupSections`, `lookupAllocatableSection`, `loadBinaryFormat`, and `BinaryCoverageReader::create` handle ELF/COFF/Mach-O/Wasm differences, archive recursion, universal-binary arch selection, section alignment, COFF’s extra leading byte, and the special testing format.
- Public integration role: `BinaryCoverageReader::readNextRecord` replays one decoded mapping into `CoverageMappingRecord` fields expected by `CoverageMapping.cpp`; this file is the low-level parser for all coverage-map producers.
- Risks/study notes: many malformed-size checks are version-sensitive; filename-hash collisions in v4+ invalidate a `FilenameRange`, effectively suppressing those mappings; Wasm/unaligned sections are copied for 8-byte alignment; Mach-O universal inputs require a valid `-arch`; MC/DC branch parameter encoding stores signed IDs as “value + 1”, so off-by-one mistakes matter.
