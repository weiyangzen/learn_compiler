# Research: sources/llvm-project/llvm/include/llvm/ProfileData/InstrProfCorrelator.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/InstrProfCorrelator.h`
- Purpose: declares the abstraction that reconstructs raw instrumentation profile records from either debug info or embedded binary metadata, mainly to make raw profiles usable when direct in-memory section layout is unavailable.
- Important symbols: `InstrProfCorrelator::ProfCorrelatorKind` selects `DEBUG_INFO` vs `BINARY`; `Context` caches section bounds, raw section pointers, Mach-O fixups, and endianness; `InstrProfCorrelatorImpl<IntPtrT>` materializes `RawInstrProf::ProfileData<IntPtrT>` and names; `DwarfInstrProfCorrelator` walks DWARF probe DIEs; `BinaryInstrProfCorrelator` reads profile/name sections directly.
- Dependencies/config: tightly coupled to `llvm/Object`, `DWARFContext`, `BuildIDFetcher`, `InstrProf.h`, and YAML traits; 32-bit vs 64-bit pointer width is encoded by `InstrProfCorrelatorKind { CK_32Bit, CK_64Bit }`.
- Integration role: used by readers to synthesize `ProfileData`/names buffers so raw profile readers can parse counts as if the original runtime image were present.
- Risks: correctness depends on address fixups, byte swapping, and accurate section boundaries; duplicate `CounterOffset` handling via `DenseSet` suggests collision/dedup concerns; debug-info correlation can miss probes if annotations or DIE shape differ.
- Study notes: follow `Context::get`, `addDataProbe`, `correlateProfileDataImpl`, and the DWARF probe annotations (`Function Name`, `CFG Hash`, `Num Counters`) because they define the correlation contract.
