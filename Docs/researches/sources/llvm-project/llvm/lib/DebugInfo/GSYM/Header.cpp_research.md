# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/Header.cpp

Source group: `group-006325-28a09a7e7e2a`
Grouped report: `Docs/researches/groups/group-006325-28a09a7e7e2a_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/Header.cpp`
Purpose: encode/decode/validate the original fixed-layout GSYM header and pretty-print it. Important symbols are `Header::checkForError()`, which enforces magic, exact version match, address-offset sizes `{1,2,4,8}`, and bounded UUID size, plus `Header::decode()`/`encode()` and `operator==`. Dependencies are `GsymDataExtractor`, `FileWriter`, and LLVM formatting/output support; this file is the ABI boundary for v1 header serialization. Risks/study notes: `encode()` writes the full `UUID` array regardless of `UUIDSize`, so on-disk layout depends on the struct contract rather than the logical UUID length.
