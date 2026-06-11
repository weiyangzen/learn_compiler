# Research: sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoDarwin.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoDarwin.h`
Purpose: Darwin/Mach-O syntax specialization of `MCAsmInfo`. Important symbols: constructor, overrides for section switching and code alignment, and static `isSectionAtomizableBySymbols`. Dependencies: `MCSection`, `Triple`, `raw_ostream`. Integration role: centralizes Mach-O assembly conventions, including symbol-based atomization decisions relevant to dead stripping and cstring-like sections. Risks/study notes: atomizability is content/section-type sensitive, so callers should use the helper instead of guessing from segment/section names.
