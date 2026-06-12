# Research: sources/linux/arch/mips/include/asm/dec/prom.h

## Purpose
DECstation PROM interface. It acts as a board or SoC contract that platform code uses to describe address maps, interrupt bits, and feature wiring.

## Important APIs/Data Structures
Typedef aliases include `pagesize`. Exported entry points include `prom_is_rex()`, `prom_meminit()`, `prom_identify_arch()`, `prom_init_cmdline()`, `register_prom_console()`. The macro surface is anchored by `VEC_RESET`, `PMAX_PROM_ENTRY`, `PMAX_PROM_HALT`, `PMAX_PROM_AUTOBOOT`, `PMAX_PROM_OPEN`, `PMAX_PROM_READ`, `PMAX_PROM_CLOSE`, `PMAX_PROM_LSEEK`, `PMAX_PROM_GETCHAR`, `PMAX_PROM_PUTCHAR`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `prom_is_rex()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/types.h`, `asm/addrspace.h`. Compile-time variation is controlled by `CONFIG_CPU_R3000`, `CONFIG_64BIT`.

## Integration Points
DECstation board setup, memory/error handling, and interrupt code are the main consumers.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 164 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds. Runtime confidence usually depends on platform-specific boot and device initialization succeeding, since many values are hardware-facing.
