# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCELFStreamer.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCELFStreamer.cpp`
Adds Hexagon-specific ELF streaming behavior: bundle-only instruction emission, used-expression visitation, small-data/common symbol placement based on `gpsize`, and emission of target attribute tags from subtarget feature bits. Important symbols are `GPSize`, `emitInstruction`, `HexagonMCEmitCommonSymbol`, `HexagonMCEmitLocalCommonSymbol`, `featureToArchVersion`, and `HexagonTargetStreamer::emitTargetAttributes`; dependencies include `HexagonMCInstrInfo`, ELF sections/symbols, and Hexagon attribute enums. Risks: `emitInstruction` asserts bundle form, common-symbol placement depends on accurate access-size inputs and `GPSize`, and feature-to-attribute mapping must track architecture feature definitions exactly.
