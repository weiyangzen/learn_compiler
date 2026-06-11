# Research: sources/llvm-project/llvm/include/llvm/MC/MCWasmStreamer.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCWasmStreamer.h`
Wasm object streamer specialization overrides section changes, label placement, symbol attributes, common/local common handling, ELF-style size assignment, `.ident`, and finalization, with one explicit state bit `SeenIdent`. It is the Wasm-specific `MCObjectStreamer` front-end; reset semantics show that `.ident` handling is per-emission state, not global.
