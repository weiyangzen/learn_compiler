# Research: sources/llvm-project/llvm/lib/BinaryFormat/COFF.cpp

Source group: `group-006264-23e55c3ce52b`
Grouped report: `Docs/researches/groups/group-006264-23e55c3ce52b_research.md`

## `sources/llvm-project/llvm/lib/BinaryFormat/COFF.cpp`
- Purpose: encodes COFF long section-name string-table offsets into the fixed-width section name field.
- Important symbols: `Max7DecimalOffset`, `MaxBase64Offset`, internal `encodeBase64StringEntry`, public `llvm::COFF::encodeSectionName`.
- Dependencies: `COFF::NameSize`, `SmallVector`, `Twine`, `memcpy`; behavior depends on COFF section-name encoding rules.
- Integration role: utility for writers/emitters that must serialize section names referencing the COFF string table.
- Risks: caller must provide an adequately sized output buffer; the function does not null-terminate; offsets above `MaxBase64Offset` are rejected; partial overwrite semantics mean caller should initialize the destination if full padding matters.
- Study notes: encoding is decimal for offsets up to 7 digits, then `//` plus 6 base64 chars.
