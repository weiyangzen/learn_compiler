# Research: sources/linux/tools/perf/util/annotate-arch/annotate-arc.c

## Purpose

Creates perf annotation architecture metadata for ARC disassembly.

## Important APIs/Data Structures

Exports `arch__new_arc`, allocating `struct arch`, setting name `"arc"`, copying machine/e_flags ID, and setting objdump comment character to `';'`.

## Control Flow

Allocation succeeds and returns the initialized arch object, or returns null on allocation failure.

## Dependencies

Depends on perf disasm architecture definitions, Linux compiler annotations, and zalloc.

## Integration Points

Used by annotation/disassembly architecture factory code when an ARC ELF machine is encountered.

## Risks

No instruction operation association is provided, so ARC annotate features are limited to generic disassembly parsing. Caller owns the allocated arch.

## Test/Build Signals

Build ARC support and annotate an ARC perf.data or disassembly sample; verify comments parse with `;`.
