# Research: sources/llvm-project/llvm/lib/MC/MCXCOFFStreamer.cpp

Source group: `group-006363-f96f76374966`
Grouped report: `Docs/researches/groups/group-006363-f96f76374966_research.md`

## `sources/llvm-project/llvm/lib/MC/MCXCOFFStreamer.cpp`
Implements the XCOFF `MCObjectStreamer` specialization. It primarily adapts generic streamer events into XCOFF symbol metadata, relocation requests, and writer-side exception / cinfo records.

Important symbols and behaviors: `changeSection` patches a csect’s qualified-name symbol fragment for DWARF and `XMC_PR` csects to avoid bad symbol-difference evaluation; `emitSymbolAttribute` maps LLVM attrs to XCOFF storage classes/visibility (`C_EXT`, `C_HIDEXT`, `C_WEAKEXT`, `SYM_V_*`); `emitXCOFFRefDirective` emits an `R_REF` fixup to keep referenced symbols from binder garbage collection; `emitXCOFFExceptDirective` and `emitXCOFFCInfoSym` forward structured records into `XCOFFObjectWriter`.

`emitCommonSymbol` is more than bookkeeping: it marks external-ness from storage class, sets common size/alignment, updates the represented csect alignment, then emits actual alignment/zero fill into the current section. Risks/study notes: unsupported attrs call `report_fatal_error("Not implemented yet.")`, `.rename` support is intentionally restricted to explicit rename state already stored on the symbol, and local-common handling simply delegates to common-symbol emission on the csect symbol, so symbol/section ownership is worth tracing with the header definitions.
