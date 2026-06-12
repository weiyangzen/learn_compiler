# Research: sources/llvm-project/lld/test/ELF/compressed-input-err-zstd.s

## Purpose
Checks the diagnostic emitted when an input object contains a zstd-compressed section but lld was built without zstd support.

## Important APIs/Data Structures
Uses a YAML-generated ELF64 relocatable object with `.debug_info`, `SHF_COMPRESSED`, and an ELF compression header whose type is `ELFCOMPRESS_ZSTD`.

## Control Flow
Under `UNSUPPORTED: zstd`, `yaml2obj` creates the object and `not ld.lld` links it. `FileCheck` validates that lld rejects the compressed input because the zstd backend is unavailable.

## Dependencies
Runs only in configurations without zstd support; uses `yaml2obj`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers lld's compressed input validation and feature-gating path before any zstd decompression can occur.

## Risks
Without this check, lld could misclassify zstd input, emit a generic corruption error, or attempt to use unavailable decompression support.

## Test/Build Signals
The link must fail with an error naming `.debug_info`, `ELFCOMPRESS_ZSTD`, and the lack of zstd support.
