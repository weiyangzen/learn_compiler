# Research: sources/llvm-project/llvm/include/llvm/Support/AArch64AttributeParser.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AArch64AttributeParser.h`
Purpose: declares an AArch64 ELF build-attribute parser and a compact extracted representation.

Important symbols/configuration: `AArch64AttributeParser` subclasses `ELFExtendedAttrParser`, using a shared tags-name map from `returnTagsNamesMap()`. `AArch64BuildAttrSubsections` models parsed output with nested `PauthSubSection` and `AndFeatures`. `extractBuildAttributesSubsections` extracts the compact struct from a parser instance.

Dependencies: depends on `ELFAttrParserExtended.h`, `ELFAttributes.h`, `Compiler.h`.

Integration role: support-layer parser for toolchain components that print or consume AArch64 build attributes.

Risks: parser details are out-of-line; this header only exposes shape. `returnTagsNamesMap()` returns a mutable static vector reference, so initialization/lifetime discipline matters in implementation.

Study notes: pair this with `AArch64BuildAttributes.h`; one defines parsing, the other defines vocabulary.
