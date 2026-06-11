# Research: sources/llvm-project/llvm/include/llvm/MC/MCSymbol.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbol.h`
Base MC symbol stores name-table entry reuse, kind (`Regular`, `Equated`, `Common`), fragment/section/absolute association, external/private/weak/reloc flags, common alignment encoding, generic flags/index, and either offset/common size/value through a union. Important behavior includes lazy fragment discovery for non-weak aliases, redefinable symbols, common declaration checks, and absolute pseudo-fragment handling; risk comes from bit-packed state, many accessor preconditions, and the fact that symbol “definition” semantics depend on fragment state rather than a standalone enum.
