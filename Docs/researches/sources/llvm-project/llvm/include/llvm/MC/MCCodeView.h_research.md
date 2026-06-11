# Research: sources/llvm-project/llvm/include/llvm/MC/MCCodeView.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCCodeView.h`
Purpose: state holder and emitter for CodeView `.cv_file`, `.cv_loc`, inline line tables, and def-range records. Important symbols: `MCCVLoc`, `MCCVFunctionInfo`, and `CodeViewContext` with file registration, function/inlined-call-site tracking, line entry accumulation, string/checksum tables, and emission/encoding routines. Dependencies: `MCAssembler`, `MCObjectStreamer`, sections/symbols/fragments, dense/string maps, deques/vectors. Integration role: parallel to DWARF support but specialized for COFF/CodeView debug info generation. Risks/study notes: function IDs can represent both real functions and inline sites; line extents and inlined-at map collapsing are nontrivial and central to correct inline debug reconstruction.
