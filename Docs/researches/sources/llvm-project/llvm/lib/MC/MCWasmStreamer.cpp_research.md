# Research: sources/llvm-project/llvm/lib/MC/MCWasmStreamer.cpp

Source group: `group-006362-126049380eab`
Grouped report: `Docs/researches/groups/group-006362-126049380eab_research.md`

## `sources/llvm-project/llvm/lib/MC/MCWasmStreamer.cpp`
- Purpose: Wasm-specific `MCObjectStreamer` behavior; labels are upgraded to TLS when emitted in TLS segments, section changes register group/section-begin symbols with the assembler, symbol attributes are mapped onto `MCSymbolWasm`, and `finishImpl` emits frame data before final object completion.
- Integration/risk/study notes: depends on `MCSectionWasm`, `MCSymbolWasm`, and wasm segment flags; many generic attributes are unsupported, common/local-common symbols are rejected, and TLS-ness is inferred from the current section at label emission time, which is the key policy detail to remember.
