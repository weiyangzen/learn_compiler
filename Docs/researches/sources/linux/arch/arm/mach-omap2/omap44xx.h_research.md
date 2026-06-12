# Research: sources/linux/arch/arm/mach-omap2/omap44xx.h

## Purpose
Defines key physical base addresses and interrupt-related constants for OMAP44xx interconnects and core peripherals.

## Important APIs/Data Structures
- Bus bases: `L4_44XX_BASE`, `L4_WK_44XX_BASE`, `L4_PER_44XX_BASE`, `L4_EMU_44XX_BASE`, `L3_44XX_BASE`.
- Major peripheral bases: EMIF, DMM, CM/PRM/PRCM_MPU, GPMC, SCM/CTRL, GIC, local TWD, L2 cache, WakeupGen, MCPDM, SAR RAM, mailbox, USB, MMUs.
- IRQ constants `IRQ_SIR_IRQ` and `OMAP44XX_IRQ_GIC_START`.

## Control Flow
Header only. It is an address/constant inventory used by early init, SMP, IRQ, and PM code.

## Dependencies
- None locally.

## Integration Points
- `iomap.h` and `io.c` use these bases to create fixed mappings.
- `omap-headsmp.S`, `omap4-common.c`, `omap-mpuss-lowpower.c`, and `omap-wakeupgen.h` consume several of the core addresses directly.

## Risks
- Several subsystems depend on these values before dynamic discovery is possible, so mistakes fail early and broadly.
- The file mixes general bus bases with block-specific constants, increasing the blast radius of incorrect edits.

## Test/Build Signals
- Header-only; successful SMP bring-up, IRQ init, and low-power behavior indirectly validate the definitions.
