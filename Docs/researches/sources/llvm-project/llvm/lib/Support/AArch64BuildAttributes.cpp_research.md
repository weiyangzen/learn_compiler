# Research: sources/llvm-project/llvm/lib/Support/AArch64BuildAttributes.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/Support/AArch64BuildAttributes.cpp`
- Purpose: string/enum conversion helpers for AArch64 build-attribute vendors, subsection optionality, subsection types, and known tag names.
- Important symbols: `getVendorName/ID`, `getOptionalStr/ID`, `getSubsectionOptionalUnknownError`, `getTypeStr/ID`, `getSubsectionTypeUnknownError`, `getPauthABITagsStr/ID`, `getFeatureAndBitsTagsStr/ID`.
- Dependencies: `llvm::StringSwitch` and enums/constants declared in `AArch64BuildAttributes.h`.
- Integration role: shared parsing/printing vocabulary for assembly/object build-attribute tooling.
- Risks: invalid vendor IDs hit `assert(0)` while most other unknown inputs degrade to empty string or `_NOT_FOUND`, so error handling is intentionally inconsistent between API directions.
- Study notes: `getTypeID()` accepts both lowercase and uppercase spellings for `uleb128` and `ntbs`; most other parsers are exact-string matches.
