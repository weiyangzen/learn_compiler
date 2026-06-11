# Research: sources/llvm-project/llvm/include/llvm/MC/MCSectionELF.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSectionELF.h`
ELF section specialization stores `sh_type`, `sh_flags`, `EntrySize`, optional group signature plus COMDAT bit (`PointerIntPair`), optional `SHF_LINK_ORDER` target symbol, and writer offsets. Constructor side effects matter: grouped sections require a signature symbol and mark it as a signature; study the invariants around group membership, uniqueness, and `LinkedToSym` because accessors assume those relationships are already valid.
