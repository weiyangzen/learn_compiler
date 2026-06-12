# Research: sources/llvm-project/lld/ELF/Writer.h

## Purpose

`Writer.h` exposes the small public interface of the ELF writer subsystem. It hides the large templated implementation in `Writer.cpp` while declaring the entry point for writing an ELF result and a few helper functions needed by other ELF linker components.

## Important APIs/data structures

The primary API is `template <class ELFT> void writeResult(Ctx &ctx)`, which writes the final output for one ELF class/endianness instantiation. `addReservedSymbols(Ctx &ctx)` creates linker-defined symbols such as `_GLOBAL_OFFSET_TABLE_`, `.TOC.`, MIPS `_gp`, `__ehdr_start`, `__executable_start`, `__dso_handle`, and standard section boundary symbols where applicable. `includeInSymtab(Ctx &, const Symbol &)` decides whether a symbol belongs in the regular symbol table. `getSectionRank(Ctx &, OutputSection &osec)` provides section-ordering classification used by writer sorting logic.

The header forward-declares `OutputSection` and includes `Config.h`, which supplies `Ctx`, `Symbol`, and configuration types through the ELF linker context.

## Control flow

Other linker code calls `writeResult<ELFT>` after input parsing, symbol resolution, synthetic-section creation, and relocation scanning setup have prepared `Ctx`. The selected `ELFT` determines ELF word size and endianness. `writeResult` constructs the internal `Writer<ELFT>` implementation in `Writer.cpp`, which performs final section/symbol processing, layout, validation, and file emission.

`addReservedSymbols` is called from finalization before relocation scanning and symbol-table population, because later relocation and export decisions depend on these synthesized definitions. `includeInSymtab` is consulted while populating `.symtab`. `getSectionRank` participates in sorting output sections and orphan sections.

## Dependencies

`Writer.h` depends only on `Config.h` and forward declarations to keep compile-time coupling low. Its declarations depend semantically on `Ctx`, `Symbol`, and `OutputSection`, with implementations in `Writer.cpp` depending on synthetic sections, target hooks, linker scripts, relocations, and output sections.

## Integration points

The writer entry point is selected via `invokeELFT`-style dispatch elsewhere in the ELF driver. `addReservedSymbols` integrates symbol-table state with architecture-specific reserved symbols and later relocation scanning. `includeInSymtab` is shared with symbol-table construction logic. `getSectionRank` is shared with output-section sorting and linker-script orphan placement behavior.

## Risks

Because this header is intentionally narrow, the main risks are contract and ordering risks. Calling `writeResult` before `Ctx` is fully prepared will fail deep in finalization. Adding declarations here increases coupling to the writer subsystem. `addReservedSymbols` must remain in sync with architecture ABI requirements and with `Writer.cpp` finalization order. `includeInSymtab` and `getSectionRank` affect observable symbol and section layout compatibility.

## Test/build signals

Build signals include successful inclusion from ELF driver and related components without requiring the full writer implementation. Behavioral tests should exercise `writeResult` for all `ELFT` instantiations, linker-defined reserved symbols, symbol-table inclusion policies, and section ranking effects on output order, especially with linker scripts and orphan sections.
