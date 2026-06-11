# Research: sources/llvm-project/llvm/lib/MC/MCWinCOFFStreamer.cpp

Source group: `group-006363-f96f76374966`
Grouped report: `Docs/researches/groups/group-006363-f96f76374966_research.md`

## `sources/llvm-project/llvm/lib/MC/MCWinCOFFStreamer.cpp`
Implements the Windows COFF `MCObjectStreamer` front-end that turns assembler directives into COFF-oriented fragments, fixups, symbol metadata, and late writer state. Two local `MCTargetExpr` subclasses are notable: `MCCOFFSectionNumberTargetExpr` materializes a section number via `WinCOFFObjectWriter::getSectionNumber`, and `MCCOFFSectionOffsetTargetExpr` materializes a symbol’s offset within its section.

Key behaviors are COFF-specific symbol/state mutation: `emitSymbolAttribute` maps LLVM symbol attrs to COFF weak/global flags, `begin/endCOFFSymbolDef` manage in-progress `.def` state via `CurSymbol`, `emitCOFFSafeSEH` emits `.sxdata` records only for `Triple::x86`, and the various `emitCOFF*` helpers create fixups such as `FK_SecRel_2`, `FK_SecRel_4`, and `FK_Data_4`. `emitCommonSymbol` also diverges by toolchain: MSVC enforces max 32-byte alignment and rounds size up, while non-MSVC emits `-aligncomm:` into `.drectve`.

Integration-wise this file is the assembler-side producer for `WinCOFFObjectWriter`: it registers section begin/COMDAT symbols early, populates addrsig / call-graph-profile sections in `finishImpl`, and ensures CodeView finalization via `getCVContext().finish()`. Risks/study notes: several directives remain hard-fail unimplemented (`emitIdent`, `emitWinEHHandlerData`, `emitSymbolDesc`); `MCCOFFSectionOffsetTargetExpr::evaluateAsRelocatableImpl` returns `true` even when offset lookup fails, so study how downstream fixup handling interprets that; and the streamer intentionally preserves relocations for linker features rather than over-resolving symbol differences.
