# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/LineTable.cpp

Source group: `group-006325-28a09a7e7e2a`
Grouped report: `Docs/researches/groups/group-006325-28a09a7e7e2a_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/LineTable.cpp`
Purpose: compact line-table codec with a DWARF-like bytecode and on-the-fly lookup support. Core pieces are the opcodes (`EndSequence`, `SetFile`, `AdvancePC`, `AdvanceLine`, special opcodes), shared `parse()` callback walker, `encodeSpecial()`, `LineTable::encode()`, `decode()`, and `lookup()`. Dependencies are `GsymDataExtractor` and `FileWriter`; integration-wise this is used both for full materialization and cheap address-to-line queries without caching all rows. Risks/study notes: encoding chooses a bounded `MinLineDelta..MaxLineDelta` window heuristically for density, so odd line-delta distributions fall back to more verbose opcodes; lookup only succeeds after at least one emitted row, so addresses before the first row are reported as absent.
