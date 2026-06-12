# Research: sources/llvm-project/bolt/lib/Rewrite/GNUPropertyRewriter.cpp

## Purpose

`GNUPropertyRewriter.cpp` reads `.note.gnu.property` metadata and records architecture feature bits needed by the rewrite pipeline. In this implementation, the meaningful output is AArch64 BTI detection, which sets `BinaryContext` state when `GNU_PROPERTY_AARCH64_FEATURE_1_BTI` is present.

## Important APIs and Data Structures

- `GNUPropertyRewriter final : MetadataRewriter` implements `sectionInitializer()`.
- `decodeGNUPropertyNote(StringRef Desc)` parses GNU property descriptors inside a note descriptor payload.
- `BC.getUniqueSectionByName(".note.gnu.property")` locates the note section.
- `DataExtractor` and `DataExtractor::Cursor` read note headers and descriptor fields with target endianness.
- `ELF::NT_GNU_PROPERTY_TYPE_0`, `ELF::GNU_PROPERTY_AARCH64_FEATURE_1_AND`, and `ELF::GNU_PROPERTY_AARCH64_FEATURE_1_BTI` identify relevant note and feature types.
- `BC.setUsesBTI()` and `BC.usesBTI()` publish the result.
- `createGNUPropertyRewriter(BinaryContext &BC)` constructs the rewriter with name `gnu-property-rewriter`.

## Control Flow

The section initializer first looks for `.note.gnu.property`; absence is normal and returns success. It then walks note records by reading `namesz`, `descsz`, and `type`, aligning the name and descriptor offsets to 4 bytes. Notes with type `NT_GNU_PROPERTY_TYPE_0`, a name starting with `GNU`, and a non-empty descriptor are decoded.

`decodeGNUPropertyNote()` walks the property descriptor array. It reads each `pr_type` and `pr_datasz`, validates bounds, and for AArch64 feature descriptors requires a 4-byte data payload. Matching feature values are ORed together. After all notes are processed, AArch64 binaries set the BTI flag if the accumulated features include the BTI bit.

## Dependencies

The file depends on the metadata rewriter interface, `BinaryContext`, LLVM ELF constants, `DataExtractor`, command/error support, target endianness from `BC.AsmInfo`, and code pointer size for GNU property alignment.

## Integration Points

The rewriter runs in the section-initializer phase, before code emission decisions that may need to know whether the binary uses BTI. Its result is stored in `BinaryContext`, making the parsed property visible to later architecture-specific passes and emitters.

## Risks

Malformed note sizes or property sizes return executable format errors and abort through `MetadataManager`. The descriptor alignment uses the code pointer size, so correctness depends on `BC.AsmInfo` matching the object being parsed. Only AArch64 feature descriptors are interpreted; other GNU property types are skipped. The note name check uses `starts_with("GNU")`, which is permissive relative to exact string matching.

## Test and Build Signals

Tests should cover absence of `.note.gnu.property`, a valid AArch64 BTI note, multiple property descriptors whose feature bits must be ORed, and malformed bounds or descriptor sizes. Runtime signals include `BOLT-INFO: binary is using BTI` when BTI is detected. Build signals include successful use of LLVM ELF constants and `DataExtractor` cursor error paths.
