# Research: sources/linux/arch/mips/include/asm/jazz.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Typedef aliases include `data`. Inline helpers include `pica_set_led()`, `r4030_delay()`, `r4030_read_reg16()`, `r4030_read_reg32()`, `r4030_write_reg16()`, `r4030_write_reg32()`. The macro surface is anchored by `JAZZ_LOCAL_IO_SPACE`, `PICA_ASIC_REVISION`, `PICA_LED`, `LED_DOT`, `LED_SPACE`, `LED_0`, `LED_1`, `LED_2`, `LED_3`, `LED_4`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `pica_set_led()`, `r4030_delay()`, `r4030_read_reg16()`, `r4030_read_reg32()`, `r4030_write_reg16()`, `r4030_write_reg32()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong.

## Test/Build Signals
The header is 310 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.
