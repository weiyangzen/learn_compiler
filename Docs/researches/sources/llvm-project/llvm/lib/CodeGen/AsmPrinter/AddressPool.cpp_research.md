# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AddressPool.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AddressPool.cpp`
Implements `AddressPool` emission for DWARF address tables: `getIndex` interns symbols with TLS awareness, `emitHeader` writes DWARF v5 `debug_addr` contribution headers, and `emit` writes entries in index order with the contribution base label used by `DW_AT_addr_base`. Dependencies are `AsmPrinter`, MC sections/expressions, and object-file lowering. Risks/study notes: emission is DWARF-version-sensitive, ordering is explicitly by assigned pool number rather than DenseMap iteration, and TLS entries use target-specific debug TLS symbol lowering.
