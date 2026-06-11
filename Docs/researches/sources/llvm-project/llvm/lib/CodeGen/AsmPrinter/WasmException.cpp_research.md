# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WasmException.cpp

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WasmException.cpp`
- Purpose: adapts generic EH streaming to WebAssembly EH semantics and emits required ELF symbol size metadata for LSDA data.
- Important symbols: `endFunction` checks whether any landing pad has a Wasm landing-pad index, emits the exception table, then emits an end label and `emitELFSize` for the LSDA symbol; overridden `computeCallSiteTable` treats call-site entries as landing-pad-indexed handlers rather than potentially-throwing call ranges.
- Dependencies/configuration: depends on `MachineFunction::hasWasmLandingPadIndex/getWasmLandingPadIndex`, generic `EHStreamer::emitExceptionTable`, and Wasm EH lowering guarantees from `WasmEHPrepare`.
- Integration role: specialized EH streamer for Wasm, where unwinding is VM-driven and LSDA lookup is keyed by landing pads/catches instead of native call-site PCs.
- Risks/study notes: table ordering must match `WasmEHPrepare`’s assigned indices exactly; single `catch (...)` pads are intentionally skipped, so “no LSDA” can be valid even with EH constructs present.
