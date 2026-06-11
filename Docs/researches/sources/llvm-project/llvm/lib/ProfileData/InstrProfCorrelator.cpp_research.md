# Research: sources/llvm-project/llvm/lib/ProfileData/InstrProfCorrelator.cpp

Source group: `group-006376-db7345d10460`
Grouped report: `Docs/researches/groups/group-006376-db7345d10460_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/InstrProfCorrelator.cpp`
- Purpose: reconstructs profile metadata from external artifacts when raw profiles need correlation against DWARF debug info or object-file sections instead of embedded covdata/covname payloads.
- Important symbols/configuration: `getInstrProfSection` normalizes COFF names, `InstrProfCorrelator::Context::get` loads counters/data/name sections plus Mach-O chained fixups, factory `get(...)` selects debug-info vs binary mode and 32/64-bit correlator implementations, `DwarfInstrProfCorrelator` scans `DW_TAG_variable` probes and LLVM annotations, and `BinaryInstrProfCorrelator` walks `RawInstrProf::ProfileData`.
- Dependencies/integration/risks/study notes: depends on `ObjectFile`, Mach-O, DWARF, and `collectGlobalObjectNameStrings`; it feeds the raw reader’s correlation path; risks are partial format support only, warning-only drops of incomplete probes, and absolute-to-relative counter conversions; study by comparing how DWARF mode and binary mode both end up calling `addDataProbe`.
