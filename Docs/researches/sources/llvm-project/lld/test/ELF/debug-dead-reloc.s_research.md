# Research: sources/llvm-project/lld/test/ELF/debug-dead-reloc.s

## Purpose
Main cross-architecture test for tombstoning debug relocations to discarded sections under GC and COMDAT deduplication, with `--emit-relocs` coverage.

## Important APIs/Data Structures
Uses x86-64 and AArch64 callers, discarded `.text.1`/`.text.2`, COMDAT `.text.3` signature `group`, `.debug_loc`, `.debug_ranges`, `.debug_addr`, `.debug_names`, `.debug_foo`, and `-z dead-reloc-in-nonalloc`.

## Control Flow
The test links duplicate objects with `--emit-relocs --gc-sections` for x86-64 and AArch64. Dumps verify tombstone bytes; x86 relocation output verifies dead references are rewritten to `R_X86_64_NONE` while prevailing group references remain. An override link checks custom tombstones.

## Dependencies
Requires AArch64 and x86 plus `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readobj`, and `FileCheck`.

## Integration Points
Covers GC, COMDAT selection, architecture relocation lowering, debug tombstone policy, emitted relocations, and override option handling.

## Risks
This is a high-value regression test: errors can corrupt debug ranges, leave invalid relocations, or break cross-architecture consistency.

## Test/Build Signals
Dumps show `1` tombstones for loc/ranges, zero for some debug_addr/debug_foo references, `ffffffff`/`ffffffffffffffff` for debug_names, preserved prevailing `group` relocations, and override value `42` for `.debug_loc`.
