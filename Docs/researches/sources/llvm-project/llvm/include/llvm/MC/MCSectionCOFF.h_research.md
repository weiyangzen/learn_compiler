# Research: sources/llvm-project/llvm/include/llvm/MC/MCSectionCOFF.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionCOFF.h`
COFF-specific `MCSection` adds `Characteristics`, COMDAT symbol/selection, unique IDs, and lazily assigned WinCFI section IDs used to keep `.text` to `.pdata`/`.xdata` one-to-one for the incremental linker. Important visible policy: constructor derives `IsText`/`IsBss` from COFF flags, rejects pre-set alignment bits, and `isImplicitlyDiscardable()` treats `.debug*` as discardable; risk is mutable section metadata kept specifically to honor parser directives like `.linkonce`.
