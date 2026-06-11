# Research: sources/llvm-project/llvm/lib/MC/MCWin64EH.cpp

Source group: `group-006362-126049380eab`
Grouped report: `Docs/researches/groups/group-006362-126049380eab_research.md`

## `sources/llvm-project/llvm/lib/MC/MCWin64EH.cpp`
- Purpose: emits Windows unwind metadata for x64, ARM64, and ARM; it defines helper encoders for unwind opcodes, runtime-function table entries, and xdata records, plus `MCUnwindV2EpilogTargetExpr` for x64 Unwind v2 epilog fixups.
- Integration/risk/study notes: tightly depends on `WinEH::FrameInfo` built by `MCStreamer`, `MCAssembler` for absolute-distance evaluation, COFF image-relative relocations, and `Win64EH` opcode enums; the ARM/ARM64 paths contain extensive canonicalization, packed-unwind detection, epilog/prolog sharing, large-function segmentation, and Windows-version-specific workarounds, with many assertion/error/fatal paths if function lengths, termination markers, or opcode patterns do not fit the supported encoding rules.
