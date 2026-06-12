# Research: sources/linux/arch/mips/ath79/Makefile

## Purpose
This Makefile defines the core ath79 platform object set and conditionally includes the early printk helper.

## Important APIs/Data Structures
- `obj-y := prom.o setup.o common.o clock.o` always links the ath79 boot, common-register, and clock logic.
- `obj-$(CONFIG_EARLY_PRINTK) += early_printk.o` adds very-early UART output support.

## Control Flow
Purely build-time. Kbuild always includes the common four objects and adds early printk support only when requested.

## Dependencies
- Kbuild infrastructure and `CONFIG_EARLY_PRINTK`.

## Integration Points
This file is the build-time aggregation point for ath79 architecture support.

## Risks
- Omitting a required object here would sever core boot functionality for all ath79 boards.

## Test/Build Signals
- Successful ath79 linkage with and without early printk enabled.
