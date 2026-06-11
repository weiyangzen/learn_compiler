# Research: sources/llvm-project/llvm/lib/Support/AArch64AttributeParser.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/Support/AArch64AttributeParser.cpp`
- Purpose: defines the AArch64 build-attribute tag-name map and extracts parsed attributes into a compact `AArch64BuildAttrSubsections` structure.
- Important symbols: `AArch64AttributeParser::returnTagsNamesMap`, free function `extractBuildAttributesSubsections`.
- Dependencies: `AArch64AttributeParser` and `AArch64BuildAttributes` enums/constants.
- Integration role: post-parse normalization layer for AArch64 object/build attribute data, especially pointer-auth and feature-bit fields relevant to target/ABI behavior.
- Risks: missing attributes default silently to `0` via `value_or(0)`; feature bits are packed positionally, so enum/tag changes must stay aligned with the shifts here.
- Study notes: only two subsections are handled here: `"aeabi_pauthabi"` and `"aeabi_feature_and_bits"`.
