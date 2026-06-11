# Research: sources/llvm-project/llvm/lib/ProfileData/InstrProf.cpp

Source group: `group-006376-db7345d10460`
Grouped report: `Docs/researches/groups/group-006376-db7345d10460_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/InstrProf.cpp`
- Purpose: central implementation for instrumentation-profile naming, section naming, symbol-table population, compressed name strings, value-profile serialization/deserialization, record merge/scale/overlap logic, metadata annotation, and indexed-header parsing.
- Important symbols/configuration: hidden `cl::opt` flags for static-function path prefixes and name compression, vtable profiling toggles, `ProfOStream`, `getIRPGOFuncName`/`getPGOFuncName`, `InstrProfSymtab`, `InstrProfRecord`/`InstrProfValueSiteRecord`, `ValueProfData`, `OverlapStats`, and `IndexedInstrProf::Header::{readFromBuffer,size}`.
- Dependencies/integration/risks/study notes: tightly coupled to LLVM IR `Module`/`Function`/metadata APIs, zlib, `InstrProfReader`, and `SampleProf` canonicalization; high-risk areas are manual endianness/offset handling, LTO-specific metadata fallbacks, and subtle value deduplication done only when annotating metadata; study flow is name generation -> symtab creation -> name-string encoding -> value remap -> metadata attachment.
