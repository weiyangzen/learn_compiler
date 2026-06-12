# Research: sources/llvm-project/lld/test/ELF/compressed-input-err-zlib.s

## Purpose
Checks the diagnostic emitted when an input object contains a zlib-compressed section but lld was built without zlib support.

## Important APIs/Data Structures
Uses a YAML-generated ELF64 relocatable object with `.debug_info`, `SHF_COMPRESSED`, and an ELF compression header whose type is `ELFCOMPRESS_ZLIB`.

## Control Flow
Under `UNSUPPORTED: zlib`, `yaml2obj` creates the object and `not ld.lld` links it. `FileCheck` validates that lld rejects the compressed input because the zlib backend is unavailable.

## Dependencies
Runs only in configurations without zlib support; uses `yaml2obj`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers lld's compressed input validation and feature-gating path before any zlib decompression can occur.

## Risks
Without this check, lld could emit a generic corruption error, attempt to call an unavailable backend, or silently ignore compressed debug input.

## Test/Build Signals
The link must fail with an error naming `.debug_info`, `ELFCOMPRESS_ZLIB`, and the lack of zlib support.
