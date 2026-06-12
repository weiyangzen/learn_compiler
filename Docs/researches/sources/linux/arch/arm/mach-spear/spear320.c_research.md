# Research: sources/linux/arch/arm/mach-spear/spear320.c

## Purpose
- Adds SPEAr320-specific DMA channel tables, AMBA auxdata, and static I/O mapping on top of the shared SPEAr3xx support.
- The main implementation entry points in this file are `spear320_dt_init, spear320_map_io`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `st,spear320, st,spear320-evb, st,spear320-hmi`.

## Important APIs/Data Structures
- Key C-visible routines are `spear320_dt_init, spear320_map_io`.
- Important structures or typed globals include `pl08x_channel_data, pl022_ssp_controller, amba_pl011_data, of_dev_auxdata, map_desc`.
- Important constants/macros include `pr_fmt(fmt), SPEAR320_UART1_BASE, SPEAR320_UART2_BASE, SPEAR320_SSP0_BASE, SPEAR320_SSP1_BASE`.

## Control Flow
- Boot reaches this file through the machine descriptor, which registers `.map_io		=	spear320_map_io, .init_time	=	spear3xx_timer_init, .init_machine	=	spear320_dt_init, .restart	=	spear_restart, .dt_compat	=	spear320_dt_board_compat` for the ARM machine lifecycle.
- The implementation is organized around `spear320_dt_init` and then fans out into `spear320_map_io` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `st,spear320, st,spear320-evb, st,spear320-hmi`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/amba/pl022.h, linux/amba/pl08x.h, linux/amba/serial.h, linux/of_platform.h, asm/mach/arch.h, asm/mach/map.h, generic.h, spear.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `generic.h, spear.h`.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `DT_MACHINE_START(SPEAR320_DT, "ST SPEAr320 SoC with Flattened Device Tree")`, DT matching against `st,spear320, st,spear320-evb, st,spear320-hmi`.
- It also shares state or declarations with sibling files through `generic.h, spear.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
