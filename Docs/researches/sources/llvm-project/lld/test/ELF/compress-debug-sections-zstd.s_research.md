# Research: sources/llvm-project/lld/test/ELF/compress-debug-sections-zstd.s

## Purpose
Validates input and output handling for zstd-compressed debug sections, including decompression of assembler-compressed input and linker-side recompression.

## Important APIs/Data Structures
Uses `llvm-mc --compress-debug-sections=zstd`, lld `--compress-debug-sections=zstd`, ELF `SHF_COMPRESSED` flag, `.debug_str`, `.debug_frame`, and `.debug_loc` sections.

## Control Flow
The first link consumes zstd-compressed input without output compression and verifies readable `.debug_str`. The second link requests zstd output compression, checks section flags, decompresses with `llvm-objcopy --decompress-debug-sections`, and rechecks string contents.

## Dependencies
Requires x86 and zstd support plus `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objcopy`, and `FileCheck`.

## Integration Points
Covers lld's zstd decompressor/compressor paths and compatibility with object-copy decompression tools.

## Risks
Builds without zstd must skip this test; implementation bugs can leave bad compressed headers, lose merge-string flags, or make decompression fail.

## Test/Build Signals
Uncompressed output shows `.debug_str` as `MS`; compressed output shows `.debug_str` as `MSC`, and decompression restores the expected string dump.
