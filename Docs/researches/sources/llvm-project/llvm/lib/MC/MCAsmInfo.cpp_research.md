# Research: sources/llvm-project/llvm/lib/MC/MCAsmInfo.cpp

Source group: `group-006356-7faeb641402f`
Grouped report: `Docs/researches/groups/group-006356-7faeb641402f_research.md`

## `sources/llvm-project/llvm/lib/MC/MCAsmInfo.cpp`
- Purpose: implements `MCAsmInfo` base behavior for assembler syntax policy. Key knobs are CLI overrides `-dwarf-extended-loc` and `-use-leb128-directives`, initialization of `SupportsExtendedDwarfLocDirective` / `HasLEB128Directives`, symbol-name validation, section-directive omission, `AtSpecifier` maps, and relocatable evaluation for `MCSpecifierExpr`.
- Dependencies/integration: uses `MCStreamer`, `MCContext`, `MCExpr`, `MCValue`, and DWARF EH encodings. `getExprForFDESymbol` materializes PC-relative expressions by emitting a temp label through the streamer, so this base class participates directly in unwind/debug expression formation.
- Risks/study notes: `initializeAtSpecifiers` is one-shot and asserts on duplicates; `evaluateAsRelocatableImpl` rejects expressions with `SubSym`; name parsing is intentionally conservative except for target overrides. Good entry point for understanding what target subclasses are expected to customize.
