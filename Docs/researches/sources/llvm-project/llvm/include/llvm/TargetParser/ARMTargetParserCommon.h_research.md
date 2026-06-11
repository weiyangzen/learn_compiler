# Research: sources/llvm-project/llvm/include/llvm/TargetParser/ARMTargetParserCommon.h

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/ARMTargetParserCommon.h`
- Purpose: shared ARM/AArch64 parsing helpers for canonical arch strings, ISA/endian extraction, and branch-protection parsing.
- Important symbols: `ISAKind`, `EndianKind`, `getArchSynonym`, `getCanonicalArchName`, `parseArchISA`, `parseArchEndian`, `ParsedBranchProtection`, `parseBranchProtection`.
- Dependencies: lightweight shared header used by ARM and AArch64 parser layers.
- Integration role: consolidates string normalization and branch-protection syntax handling so target-specific parsers do not duplicate it.
- Risks/study notes: branch-protection parsing returns a structured record plus an error string, so caller-side validation/reporting matters. `getCanonicalArchName` comment documents accepted spellings precisely; malformed inputs should be expected.
