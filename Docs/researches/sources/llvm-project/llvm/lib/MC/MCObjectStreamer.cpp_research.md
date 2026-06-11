# Research: sources/llvm-project/llvm/lib/MC/MCObjectStreamer.cpp

Source group: `group-006358-6b64de7a9c8e`
Grouped report: `Docs/researches/groups/group-006358-6b64de7a9c8e_research.md`

## `sources/llvm-project/llvm/lib/MC/MCObjectStreamer.cpp`
Purpose: object-file-producing `MCStreamer` implementation. It owns `MCAssembler`, manages fragment allocation/lifetime, converts directives/instructions into `MCFragment`s, records fixups/relaxation state, and triggers final emission of DWARF, pseudo probes, and object writer output.

Important symbols/configuration:
- Constructor builds `MCAssembler` from backend/object-writer/emitter, enables auto padding from backend, and propagates `MCRelaxAll`.
- Fragment storage is performance-oriented: `FragBlockSize`, `NewFragHeadroom`, `allocFragSpace`, `newFragment`, `ensureHeadroom`, `addSpecialFragment` maintain bump-like storage and preserve `FragSpace` connectivity invariants.
- `appendContents`, `addFixup`, `emitValueImpl`, `emitBytes`, alignment/fill/nop emitters are the basic raw-data paths.
- `absoluteSymbolDiff` is a key optimization: if two symbols are in the same non-relaxable fragment fixed area, symbol subtraction is materialized immediately instead of building `MCExpr` trees or relocations.
- Instruction emission splits into `emitInstToData` vs `emitInstToFragment`. Relaxation and linker-relaxable fixups drive fragment kind changes, new-fragment boundaries, and section linker-relaxable markers.
- `changeSection` manages subsection-specific fragment lists and begin symbols; the code carefully preserves fragment/allocator invariants while switching.
- Debug/unwind emission hooks include `emitCFI*`, `emitFrames`, DWARF line ops, `emitSFrameCalculateFuncOffset`, and CodeView directive handlers.
- `finishImpl` finalizes path remapping, optional assembly-generated DWARF, line tables, pseudo probes, and then calls `MCAssembler::Finish()`.

Dependencies/integration:
- Sits between parser/MCStreamer front-end calls and `MCAssembler`/`MCObjectWriter` back-end materialization.
- Depends on `MCAsmBackend` for relaxation policy, compact unwind encoding generation, and relocation kind lookup.
- Uses `MCDwarf*`, `MCSFrameEmitter`, `MCCodeView`, and `MCPseudoProbeTable` to serialize debug/profiling metadata into sections selected earlier by `MCObjectFileInfo`.

Risks:
- Fragment-boundary correctness is subtle. Multiple methods rely on invariant preservation between `CurFrag`, `FragSpace`, and subsection tail lists; bugs here likely manifest as corrupt layouts or use-after-placement issues.
- `absoluteSymbolDiff` deliberately bails on variable symbols, linker-relaxable fragments, and variable tails; incorrect widening of that optimization would produce wrong constants after relaxation.
- `emitInstToData` forbids appending data after linker-relaxable instructions by forcing a new fragment; missing this boundary would break label-difference resolution.
- Section switching with nonzero subsections mutates per-section fragment lists and begin-symbol placement; this is sensitive to reentrancy and ordering.

Study notes:
- Treat `MCFragment` as the unit of deferred layout/relocation state.
- The class has two core jobs: fast-path immediate bytes when safe, and otherwise preserve enough structured state for assembler relaxation/layout.
- For learning, follow one path end-to-end: parser directive/instruction -> streamer method -> fragment mutation -> assembler finish.
