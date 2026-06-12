# Research: sources/llvm-project/clang-tools-extra/clang-doc/BitcodeWriter.h

## Purpose

`BitcodeWriter.h` defines clang-doc's bitcode schema constants and declares `ClangDocBitcodeWriter`, the serializer for clang-doc internal representation objects.

## Important APIs/data structures

- `VersionNumber` identifies the current bitcode version.
- `BitCodeConstants` defines record sizes, bit widths, the `DOCS` signature, and `USRHashSize`.
- `BlockId` enumerates version, namespace, enum, type, record, function, comment, reference, template, concept, variable, friend, and other block kinds.
- `RecordId` enumerates all scalar fields emitted inside those blocks.
- `FieldId` distinguishes the role of reference subblocks.
- `ClangDocBitcodeWriter` exposes `dispatchInfoForWrite()` and `emitBlock()` overloads for every supported representation type.
- Private `AbbreviationMap` and `StreamSubBlockGuard` manage bitcode abbreviation lookup and RAII subblock exit.

## Control flow

Constructing the writer immediately emits the signature, block-info metadata, and version. Callers then dispatch top-level infos or emit specific blocks. Each block uses the declared record and field IDs to produce a schema-compatible bitstream.

## Dependencies

The header depends on `Representation.h`, Clang diagnostics, LLVM dense maps, LLVM bitstream writer APIs, and LLVM/Clang basic support types.

## Integration points

This header is shared by the writer implementation and the reader, which imports it for schema IDs and constants. It is also part of the serialization path used by the mapper and any clang-doc reduction stage that writes bitcode.

## Risks

Schema changes must preserve reader compatibility and update `VersionNumber` when removing or changing IDs/constants. Adding an enum value without updating implementation maps or block record lists will compile but can fail asserts or produce unreadable bitcode.

## Test/build signals

Build signals include all `emitBlock()` declarations matching implementation overloads. Test signals include reader/writer round trips, version compatibility checks, and explicit coverage for each `BlockId`, `RecordId`, and `FieldId` used in current representation structures.
