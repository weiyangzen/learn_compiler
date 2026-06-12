# Research: sources/llvm-project/lld/test/ELF/compress-sections-special.s

## Purpose
Tests generic `--compress-sections` behavior on special non-alloc sections and rejects compression of alloc dynamic string data.

## Important APIs/Data Structures
Uses `.strtab` and `.symtab` compression requests, non-alloc section `nonalloc0`, ELF compressed section headers, and a negative `.dynstr=zlib` request.

## Control Flow
The PIE link compresses `.strtab` and `.symtab`, then `llvm-readelf -Ss -x .strtab` checks section flags and raw compressed header bytes. A shared-link command confirms `.dynstr` cannot be compressed because it is alloc.

## Dependencies
Requires x86 and zlib plus `llvm-mc`, `ld.lld`, `llvm-readelf`, and `FileCheck`.

## Integration Points
Covers generic section compression, special table section handling, and alloc-section safety checks.

## Risks
Compressing alloc sections would produce runtime-invalid ELFs; tool compatibility around compressed `SHT_SYMTAB`/`SHT_STRTAB` is intentionally fragile and documented by a warning.

## Test/Build Signals
`.symtab` and `.strtab` show compressed flag `C`, `.strtab` hex begins with an ELF compression header, and `.dynstr=zlib` emits a `SHF_ALLOC` error.
