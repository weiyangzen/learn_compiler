# Research: sources/llvm-project/llvm/include/llvm/ProfileData/DataAccessProf.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/DataAccessProf.h`

- Purpose: declares storage and serialization APIs for data-access profiling records used by static data partitioning and related profile-guided analysis.
- Important symbols/config:
  - Public record types: `SourceLocation`, `DataAccessProfRecord`, `SymbolHandle`/`SymbolHandleRef`.
  - Internal compact refs: `internal::SourceLocationRef`, `internal::DataAccessProfRecordRef`.
  - `DataAccessProfData`: owns records, canonicalized strings, known-cold symbol sets, and serialization/deserialization helpers.
  - Mutators: `setDataAccessProfile(...)`, `addKnownSymbolWithoutSamples(...)`.
  - Queries: `getProfileRecord`, `isKnownColdSymbol`, array-ref getters for internal collections.
- Dependencies: uses `InstrProf.h`, LLVM allocators/string saver, `MapVector`, `SetVector`, and variant-based symbol IDs.
- Integration role: packages sampled/static data-access facts into a reusable profile container that can be embedded alongside other profiling formats.
- Risks:
  - Symbol identity is a variant of stable symbol name or string-literal content hash; callers must canonicalize consistently before lookup.
  - Duplicate records are treated as errors; aggregation must happen before insertion.
- Study notes: note the split between owned external-facing data (`std::string`) and arena-backed internal refs (`StringRef`) for compact storage.
