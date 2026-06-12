# Research: sources/linux/arch/arm/boot/compressed/misc-ep93xx.h

## Purpose
Adds EP93xx-specific pre-decompression hardware cleanup helpers so the generic ARM decompressor can protect the destination kernel image from stray platform activity.

## Important APIs/Data Structures
Important helpers are `__raw_readl`, `__raw_writeb`, `__raw_writel`, `ep93xx_ethernet_reset`, `ts72xx_watchdog_disable`, and `ep93xx_decomp_setup`. The file also defines the hard-coded physical register addresses used for the Ethernet MAC self-control register and TS72xx watchdog block.

## Control Flow
The setup flow first conditionally disables the TS72xx watchdog, then checks a list of EP93xx machine types and resets the Ethernet MAC on affected boards. The reset helper sets the reset bit and spins until hardware clears it.

## Dependencies
Depends on `<asm/mach-types.h>` for `machine_is_*()` board detection macros. It is included by `misc.c` only when `CONFIG_ARCH_EP93XX` is selected, and it assumes direct physical register access is legal during decompressor execution.

## Integration Points
The generic `decompress_kernel` path calls `ep93xx_decomp_setup()` before `arch_decomp_setup()`. This makes the board quirk handling happen early enough to avoid DMA or watchdog interference with the inflated kernel image.

## Risks
The helpers hard-code physical addresses and machine lists, so stale board coverage or SoC revisions can leave the decompressor exposed to DMA corruption. Busy-wait reset logic also assumes the hardware will respond promptly without timeouts.

## Test/Build Signals
Build-time coverage is controlled by `CONFIG_ARCH_EP93XX`. Runtime success is mostly negative evidence: decompression should proceed without DMA scribbling on the output image and without watchdog resets during early boot.
