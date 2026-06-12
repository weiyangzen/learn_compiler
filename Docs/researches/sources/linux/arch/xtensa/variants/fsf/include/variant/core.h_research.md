# Research: sources/linux/arch/xtensa/variants/fsf/include/variant/core.h

## Purpose
This generated header describes the `fsf` Xtensa variant, an older big-endian LX2.0.0-style core. It supplies the compile-time hardware contract for the Xtensa Linux port when targeting that configuration.

## Important APIs/Data Structures
- ISA macros show a big-endian, windowed-register core with 64 address registers, `THREADPTR`, but no MAC16, no coprocessors, no `S32C1I`, and no release-sync instructions.
- Cache macros describe 8 KiB I-cache and 8 KiB D-cache, 16-byte lines, two-way associativity, and a non-writeback D-cache.
- Interrupt metadata advertises 17 interrupts, 3 timers, no NMI, and only four interrupt levels, with debug at level 4.
- The privileged section provides vector, debug, and MMU metadata for the older address map and feature set.

## Control Flow
The file is compile-time metadata only. Xtensa code branches on the advertised endianness, register-file size, cache properties, and interrupt topology to select the correct low-level behavior for `fsf`.

## Dependencies
It is consumed through the Xtensa core include path and paired with `fsf` `tie.h` and `tie-asm.h`. Assembly entry code, cache code, interrupt code, and MMU code all depend on these macros.

## Integration Points
This header stands out because it combines big-endian operation, 64 AREGS, and a relatively minimal feature set. That combination affects ABI-sensitive assembly, memory access helpers, cache maintenance, and scheduler context handling.

## Risks
Old-generation headers are easier to misuse with code written for newer LX4/LX6-style variants. The lack of NMI and coprocessors changes trap assumptions, and the big-endian setting affects every MMIO and data-path integration point.

## Test/Build Signals
Build signals include successful assembly and linking of big-endian Xtensa code with 64-register-window support. Runtime signals are correct interrupt handling across the reduced interrupt topology and correct operation of the older cache/MMU model.
