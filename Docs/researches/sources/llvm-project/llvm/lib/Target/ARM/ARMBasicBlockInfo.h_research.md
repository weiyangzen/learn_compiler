# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMBasicBlockInfo.h

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBasicBlockInfo.h`
- Purpose: declares the lightweight data model and helper class for conservative per-basic-block layout accounting.
- Important symbols: `UnknownPadding()` computes worst-case padding from partially known low bits; `BasicBlockInfo` stores `Offset`, `Size`, `KnownBits`, `Unalign`, and `PostAlign`, with helpers `internalKnownBits()`, `postOffset()`, and `postKnownBits()`. `ARMBasicBlockUtils` owns the vector of these records and exposes block-size/range adjustment helpers.
- Dependencies/config: depends on `ARMBaseInstrInfo`, `ARMMachineFunctionInfo`, `MathExtras`, and `Align`. Thumbness is cached from `ARMFunctionInfo`.
- Integration role: this header packages the conservative layout model reused by `ARMBlockPlacement` and any other pass needing quick offset/range reasoning without full final assembly layout.
- Risks/study notes: correctness depends on interpreting `KnownBits`/`Unalign` precisely; it is easy to misread these as exact offsets. `PostAlign` models terminator-emitted alignment directives, so branch range reasoning must use `postOffset` rather than naive `Offset + Size`.
