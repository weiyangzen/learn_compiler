# Research: sources/llvm-project/llvm/include/llvm/ProfileData/Coverage/CoverageMappingReader.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/Coverage/CoverageMappingReader.h`

- Purpose: declares format-agnostic and binary/raw readers that decode coverage mapping records into `CoverageMappingRecord` objects.
- Important symbols/config:
  - `CoverageMappingRecord`: decoded function name, hash, filenames, expressions, mapping regions.
  - Iteration API: `CoverageMappingReader` + `CoverageMappingIterator`.
  - Raw readers: `RawCoverageReader`, `RawCoverageMappingDummyChecker`, `RawCoverageMappingReader`, `RawCoverageFilenamesReader`.
  - Binary reader: `BinaryCoverageReader` with `ProfileMappingRecord`, storage for object-backed buffers, symtab, filenames, expressions, and regions.
- Dependencies: uses `CoverageMapping.h`, `InstrProf.h`, `MemoryBuffer`, object/build-id support through downstream creation routines.
- Integration role: translates object-file sections or raw mapping blobs into the uniform in-memory coverage-record representation consumed by `CoverageMapping::load`.
- Risks:
  - `CoverageMappingIterator` defers read errors until dereference and calls `llvm_unreachable` in its destructor if an error remains unconsumed; iterator clients must handle `Expected` results properly.
  - Reader instances hold backing storage solely to preserve lifetime of section data/StringRefs; misuse after destruction would invalidate references.
- Study notes: `BinaryCoverageReader::create...` is the key entry for object-backed coverage; raw readers exist to decode compact ULEB/string-encoded payloads inside those records.
