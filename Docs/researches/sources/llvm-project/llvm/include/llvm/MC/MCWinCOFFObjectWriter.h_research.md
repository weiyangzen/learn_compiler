# Research: sources/llvm-project/llvm/include/llvm/MC/MCWinCOFFObjectWriter.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCWinCOFFObjectWriter.h`
COFF object-writer layer defines target hook `getRelocType(...)`, optional relocation suppression, and a concrete `WinCOFFObjectWriter` that owns target/object/DWO writers, incremental-linker mode, section-number lookup, relocation recording, and symbol-difference resolution. Integration role is final COFF emission policy; risk is that correctness depends on COFF-specific cross-section/PC-relative resolution choices not visible here.
