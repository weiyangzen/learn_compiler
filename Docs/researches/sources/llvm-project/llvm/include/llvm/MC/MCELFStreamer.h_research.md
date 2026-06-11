# Research: sources/llvm-project/llvm/include/llvm/MC/MCELFStreamer.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCELFStreamer.h`
Purpose: ELF-flavored `MCObjectStreamer` with ELF directive and metadata support. Important symbols: `MCELFStreamer`, overrides for section changes, labels, symbol attrs, common symbols, `.size`, `.symver`, `.ident`, CGProfile emission, and ELF attributes machinery (`AttributeItem`, `AttributeSubSection`). Dependencies: `MCObjectStreamer`, ELF object writer, symbol refs, directives, backend/emitter/writer. Integration role: front-side ELF object emission layer that interprets assembler directives and accumulates ELF-specific metadata before `finishImpl`. Risks/study notes: attributes are stored for deferred emission; `SeenIdent` and CGProfile finalization imply ordering-sensitive behavior at finish time.
