# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineModuleInfoImpls.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineModuleInfoImpls.h`
- Purpose: provides object-format-specific `MachineModuleInfoImpl` subclasses for Mach-O, ELF, COFF, and Wasm.
- Important symbols: Mach-O keeps `GVStubs`, `ThreadLocalGVStubs`, and authenticated pointer stubs; ELF keeps PIC `GVStubs`, auth stubs, and `HasSignedPersonality`; COFF keeps `GVStubs`; Wasm tracks `MachineSymbolsUsed` via `SetVector<StringRef>`.
- Dependencies: `DenseMap`, `SetVector`, base `MachineModuleInfo`, `MCSymbol`, `MCExpr`.
- Integration role: target/object-emission layers use these typed side stores to collect stubs and object-format-specific symbol data while keeping generic MMI independent of file format.
- Risks: accessors mutate internal maps by insertion on lookup, so accidental queries can create state; the stub lists are returned via sorting helpers that clear the maps, meaning retrieval is also a consumption step.
- Study notes: the authenticated-pointer stub support is ABI-relevant; read with target asm/object writers to see how these lists are consumed.
