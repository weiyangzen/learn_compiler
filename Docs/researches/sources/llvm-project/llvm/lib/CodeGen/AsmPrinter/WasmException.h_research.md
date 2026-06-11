# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WasmException.h

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WasmException.h`
- Purpose: declares the Wasm-specific EH streamer subclass.
- Important symbols: overrides only lifecycle methods plus `computeCallSiteTable`; `endModule` and `beginFunction` are no-ops.
- Dependencies/configuration: inherits everything else from `EHStreamer`.
- Integration role: thin specialization layer that reuses generic LSDA emission while substituting Wasm’s landing-pad indexing model.
- Risks/study notes: because most behavior is inherited, regressions in generic EHStreamer can affect Wasm unless its custom table-shape assumptions are revalidated.
