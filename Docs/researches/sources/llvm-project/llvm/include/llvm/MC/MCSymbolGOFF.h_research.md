# Research: sources/llvm-project/llvm/include/llvm/MC/MCSymbolGOFF.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolGOFF.h`
GOFF symbol adds alternate external naming, associated data area (`ADA`), code/data/linkage attributes, and hidden/weak/indirect flags with helpers to derive binding scope/strength. Integration is tight with `MCSectionGOFF`: `setADA()` mutates the associated section’s `RequiresNonZeroLength`, so symbol configuration visibly feeds section-emission policy.
