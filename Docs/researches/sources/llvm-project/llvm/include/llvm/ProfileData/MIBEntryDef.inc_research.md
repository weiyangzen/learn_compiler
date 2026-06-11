# Research: sources/llvm-project/llvm/include/llvm/ProfileData/MIBEntryDef.inc

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/MIBEntryDef.inc`
- Purpose: single macro list defining the ordered MemInfoBlock fields used by both LLVM and compiler-rt.
- Important symbols: fields span allocation counts, access/lifetime stats, CPU locality stats, type id, density metrics, and histogram metadata/pointer; numeric tags (`AllocCount = 1` ... `AccessHistogram = 27`) are stable schema identifiers.
- Dependencies/config: consumed by `MemProf.h` and `MemProfData.inc` to generate enums, structs, serializers, YAML, getters/setters, and comparisons.
- Integration role: it is the schema spine for memprof metadata; field order and tags drive portable serialization.
- Risks: changing tags/order/types is schema-sensitive across runtime, indexed profiles, YAML, and host readers; `AccessHistogram` being `uintptr_t` makes raw in-memory representation host-layout-dependent.
- Study notes: treat this as the authoritative field inventory for memprof statistics.
