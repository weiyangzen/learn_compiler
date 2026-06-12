# Research: sources/linux/arch/mips/ath25/ar5312_regs.h

## Purpose
This header defines the AR5312/AR2312/AR2313 register map, interrupt layout, reset bits, flash-controller fields, SDRAM sizing fields, and clock-control macros used by low-level ath25 support.

## Important APIs/Data Structures
- CPU and misc IRQ constants such as `AR5312_IRQ_*` and `AR5312_MISC_IRQ_*`.
- Base addresses for WLAN, Ethernet, SDRAM control, flash control, GPIO, reset, and UART blocks.
- Bitfields for reset causes, watchdog behavior, flash bank width/timing, clock multipliers, and SDRAM bank address-check values.
- Revision constants used to distinguish AR5312 from AR2313.

## Control Flow
The header itself is declarative only. Its constants drive control flow in `ar5312.c`, especially during flash setup, memory sizing, clock derivation, and interrupt routing.

## Dependencies
- Included by AR5312-family code and the ath25 early printk path.

## Integration Points
This is the shared hardware contract for all AR5312-family boot and debug code in the ath25 directory.

## Risks
- Duplicate-looking clock-field definitions for AR5312/AR2312 are intentional but easy to misuse.
- Any incorrect address or bit definition would affect early boot paths where debugging options are limited.

## Test/Build Signals
- Build-time inclusion by `ar5312.c` and `early_printk.c`.
- Runtime confirmation comes from correct memory, flash, timer, and IRQ behavior.
