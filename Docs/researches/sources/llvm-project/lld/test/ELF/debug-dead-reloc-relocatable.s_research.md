# Research: sources/llvm-project/lld/test/ELF/debug-dead-reloc-relocatable.s

## Purpose
Verifies dead debug relocations are handled when producing a relocatable object with `ld.lld -r` and duplicate COMDAT inputs.

## Important APIs/Data Structures
Uses weak COMDAT `.text.foo`, labels `.Lfoo`/`.Lfoo_end`, `.debug_ranges`, and emitted relocation records including `R_X86_64_NONE`.

## Control Flow
The same object is linked twice with `-r`; one COMDAT copy is discarded. `llvm-readelf -r -x .debug_ranges` checks that relocations for the discarded copy become `R_X86_64_NONE` and bytes become tombstones.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-readelf`, and `FileCheck`.

## Integration Points
Targets lld's relocatable output writer, COMDAT deduplication, and non-alloc debug relocation sanitization.

## Risks
Relocatable output can preserve references longer than final links; stale relocations to discarded sections would break downstream links.

## Test/Build Signals
The relocation table has two normal `.text.foo` relocations followed by two `R_X86_64_NONE` entries, and the second range pair contains tombstone value `1`.
