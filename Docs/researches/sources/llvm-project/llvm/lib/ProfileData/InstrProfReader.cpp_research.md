# Research: sources/llvm-project/llvm/lib/ProfileData/InstrProfReader.cpp

Source group: `group-006376-db7345d10460`
Grouped report: `Docs/researches/groups/group-006376-db7345d10460_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/InstrProfReader.cpp`
- Purpose: unified reader entrypoint for indexed, raw, and text instrumentation profiles, including header parsing, temporal traces, binary IDs, name remapping, and indexed MemProf accessors.
- Important symbols/configuration: `getProfileKindFromVersion` decodes variant masks, `TextInstrProfReader` parses header flags/value profiles/traces, `RawInstrProfReader` handles raw-layout offsets plus optional correlator/build-ID correlation, `IndexedInstrProfReader` parses summaries/hash tables/vtable names/temporal traces, and `IndexedMemProfReader` converts indexed memprof payloads into higher-level records.
- Dependencies/integration/risks/study notes: depends on VFS/memory buffers, `InstrProfCorrelator`, on-disk hash tables, `ProfileSummary`, `SymbolRemappingReader`, and MemProf tables; risky code paths are version-gated pointer arithmetic, mixed in-file vs external-correlation raw layouts, and permissive text parsing edges; study by following `create()` dispatch, then raw vs indexed `readHeader()`.
