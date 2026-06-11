# Research: sources/llvm-project/llvm/include/llvm/Object/GOFF.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/GOFF.h`
- Purpose: raw record readers for IBM GOFF object records.
- Important symbols: base `Record` provides big-endian field extraction and continuation helpers; derived `TXTRecord`, `HDRRecord`, `ESDRecord`, and `ENDRecord` expose format-specific getters for offsets, lengths, names, flags, addressing modes, binding, alignment, and continuation-aware payload extraction.
- Dependencies: `llvm/BinaryFormat/GOFF.h` for enums/constants, `Endian`, `SmallString`, `raw_ostream`, `Debug`.
- Integration role: low-level record decoding used by the higher-level GOFF object-file wrapper.
- Risks: heavy static-offset parsing means any spec/version drift requires manual updates everywhere; several APIs rely on continuation records and maximum-length assumptions (`ESDMaxUncontinuedNameLength`, `MaxNameLength`); like other layout helpers, many checks are assertions.
- Study notes: the file encodes the GOFF physical-record schema directly; understanding `ESDRecord` is key because it carries most symbol/section metadata.
