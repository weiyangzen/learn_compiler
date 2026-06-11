# Research: sources/llvm-project/llvm/include/llvm/ProfileData/InstrProfReader.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/InstrProfReader.h`
- Purpose: declares all major instrumentation-profile readers: text, raw runtime dump, indexed binary, plus indexed MemProf support.
- Important symbols: `InstrProfReader` base API (`readHeader`, `readNextRecord`, profile-kind queries, lazy symtab); `InstrProfIterator`; `TextInstrProfReader`; `RawInstrProfReader<IntPtrT>` with raw-header parsing, counter/name/bitmap/value-data pointers, build-id correlation, temporal traces; `InstrProfLookupTrait` for on-disk hash-table decoding; `InstrProfReaderIndex` abstraction; `IndexedInstrProfReader`; `IndexedMemProfReader`.
- Dependencies/config: depends on `InstrProf.h`, correlator support, `OnDiskHashTable`, endian helpers, `MemProf*`, `DataAccessProf`, `ProfileSummary`, `BuildID`.
- Integration role: central entry point for profile consumers (`llvm-profdata`, `llvm-cov`, compiler profile use); factory `create(...)` dispatches by buffer/path and optional correlator/build-id fetcher.
- Risks: raw readers must keep section deltas and pointer arithmetic consistent; format-version/variant interpretation is spread across raw and indexed paths; lazy symtab construction is intentionally expensive and easy to misuse in compiler paths.
- Study notes: the most format-sensitive pieces are `RawInstrProfReader` header fields (`CountersDelta`, `BitmapDelta`, `NamesDelta`), `InstrProfLookupTrait::ReadData`, and indexed-reader summary/memprof loading.
