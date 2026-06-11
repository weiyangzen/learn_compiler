# Research: sources/llvm-project/llvm/include/llvm/ProfileData/MemProfReader.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfReader.h`
- Purpose: declares readers for MemProf profiles from raw binary and YAML sources, plus a base iterator-oriented reader over already-indexed memprof data.
- Important symbols: base `MemProfReader` exposes `InstrProfKind::MemProf`, iteration over `(GUID, MemProfRecord)`, and `takeMemProfData`; `RawMemProfReader` handles raw binary parsing, symbolization, stack filtering, and mapping raw contexts into function records; `YAMLMemProfReader` parses YAML and optional data-access profiles.
- Dependencies/config: depends on `InstrProfReader` iterator template, symbolization (`SymbolizableModule`, `LLVMSymbolizer`), object binaries, raw memprof structs, radix-tree helpers, and indexed memprof containers.
- Integration role: bridges external/raw memprof inputs into the common indexed/in-memory representation used by LLVM tooling.
- Risks: raw reader correctness depends on build-id segment filtering, address-to-module-offset mapping, and pruning unsymbolizable/runtime frames; dropping entries whose full call stack is pruned can change observed profile coverage.
- Study notes: the main flow is `readRawProfile` -> `setupForSymbolization` -> `symbolizeAndFilterStackFrames` -> `mapRawProfileToRecords`; note the optional `KeepSymbolName` path for preserving names alongside GUIDs.
