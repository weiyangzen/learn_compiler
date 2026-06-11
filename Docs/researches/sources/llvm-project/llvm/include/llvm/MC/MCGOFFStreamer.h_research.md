# Research: sources/llvm-project/llvm/include/llvm/MC/MCGOFFStreamer.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCGOFFStreamer.h`
Purpose: GOFF-specific object streamer. Important symbols: `MCGOFFStreamer`, `finishImpl`, `changeSection`, `emitLabel`, `emitSymbolAttribute`, `getWriter`, and no-op `emitCommonSymbol`. Dependencies: `MCObjectStreamer`, GOFF object writer, backend/emitter. Integration role: handles GOFF section/symbol semantics during streaming and hands final state to `GOFFObjectWriter`. Risks/study notes: common-symbol emission is unsupported here; symbol attributes likely map to GOFF linkage/binding flags and therefore matter more than in formats with simpler symbol models.
