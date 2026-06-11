# Research: sources/llvm-project/llvm/include/llvm/MC/MCDisassembler/MCDisassembler.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCDisassembler/MCDisassembler.h`
Purpose: abstract disassembler interface plus symbol metadata types. Important symbols: `SymbolInfoTy`, `XCOFFSymbolInfoTy`, `SectionSymbolsTy`, `MCDisassembler` with `DecodeStatus`, `getInstruction`, optional bundle/symbol hooks, skip heuristic, symbolizer integration, and comment stream cache. Dependencies: `MCSymbolizer`, `MCContext`, `MCSubtargetInfo`, `Error`, `ArrayRef`, XCOFF helpers. Integration role: base class for target disassemblers and the place where target decode, symbolization, and section-level heuristics meet. Risks/study notes: `DecodeStatus` bit encoding is intentional for AND-based propagation; `onSymbolStart` enables target-specific symbol preludes and can consume bytes before normal instruction decoding.
