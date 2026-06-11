# Research: sources/llvm-project/llvm/include/llvm/Support/AArch64BuildAttributes.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AArch64BuildAttributes.h`
Purpose: vocabulary header for AArch64 build attributes.

Important symbols/configuration: enums for `VendorID`, `SubsectionOptional`, `SubsectionType`, `PauthABITags`, `FeatureAndBitsTags`, and flag bits `FeatureAndBitsFlag`; each has string/id conversion declarations and “unknown” sentinel `404` values.

Dependencies: only `StringRef`.

Integration role: shared constants and conversion API used by parsers, printers, and possibly assemblers/object tools handling AArch64 build attributes.

Risks: sentinel `404` values are recognizable but ad hoc; code using raw integers must treat them carefully. No constexpr maps are visible here, so correctness depends on out-of-line implementations.

Study notes: this file is schema-like; it defines names and numeric IDs, not parsing behavior.
