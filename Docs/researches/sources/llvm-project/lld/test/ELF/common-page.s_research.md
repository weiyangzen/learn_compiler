# Research: sources/llvm-project/lld/test/ELF/common-page.s

## Purpose
Validates `-z max-page-size` and `-z common-page-size` layout rules, including truncation of common page size to max page size and validation of power-of-two inputs.

## Important APIs/Data Structures
Uses an executable `_start`, default `.comment`, ELF sections, `PT_PHDR`, `PT_LOAD`, `PT_GNU_STACK`, and lld's `-z max-page-size=`/`-z common-page-size=` options.

## Control Flow
The object is linked with 64 KiB max page size and either 4 KiB, 64 KiB, or oversized common page sizes. `llvm-readobj --sections -l` checks offsets, virtual addresses, and segment alignments; invalid non-power-of-two options are checked with `not ld.lld`.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-readobj`, `count`, and `FileCheck`.

## Integration Points
Exercises lld's segment layout algorithm, RX segment transition alignment, option parser, and diagnostic path.

## Risks
Small arithmetic changes can move section offsets or load addresses; invalid page sizes must be rejected consistently to avoid malformed ELF layout.

## Test/Build Signals
Valid links produce the checked `.text` address/offset and 65536-aligned load segments; invalid `0x10001`/`0x1001` values emit two power-of-two errors.
