# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AddressPool.h

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AddressPool.h`
Declares the `AddressPool` state: a `DenseMap` from `MCSymbol*` to numbered/TLS-tagged entries, a `HasBeenUsed` flag for type-unit fallback decisions, and the base-label API for emitted address-table contributions. Integration role is a small utility owned by DWARF emission paths; study notes are that the “used” flag is semantically important beyond caching, because address references can disqualify certain split-DWARF/type-unit layouts.
