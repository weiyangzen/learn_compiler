# Research: sources/linux/arch/arm/mach-spear/spear6xx.c

## Purpose
- Collects SPEAr6xx-specific DMA routing, DT population, mapping, and timer setup for the SPEAr600 family.
- The main implementation entry points in this file are `spear6xx_map_io, spear6xx_timer_init, spear600_dt_init`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `st,spear600`.

## Important APIs/Data Structures
- Key C-visible routines are `spear6xx_map_io, spear6xx_timer_init, spear600_dt_init`.
- Important structures or typed globals include `pl08x_channel_data, pl08x_platform_data, map_desc, clk, of_dev_auxdata`.
- The machine descriptor wires `.map_io		=	spear6xx_map_io, .init_time	=	spear6xx_timer_init, .init_machine	=	spear600_dt_init, .restart	=	spear_restart, .dt_compat	=	spear600_dt_board_compat`.

## Control Flow
- Boot reaches this file through the machine descriptor, which registers `.map_io		=	spear6xx_map_io, .init_time	=	spear6xx_timer_init, .init_machine	=	spear600_dt_init, .restart	=	spear_restart, .dt_compat	=	spear600_dt_board_compat` for the ARM machine lifecycle.
- The implementation is organized around `spear6xx_map_io` and then fans out into `spear6xx_timer_init, spear600_dt_init` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `st,spear600`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/amba/pl08x.h, linux/clk.h, linux/clk/spear.h, linux/err.h, linux/of.h, linux/of_address.h, linux/of_platform.h, linux/amba/pl080.h, and 7 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `pl080.h, generic.h, spear.h, misc_regs.h`.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `DT_MACHINE_START(SPEAR600_DT, "ST SPEAr600 (Flattened Device Tree)")`, DT matching against `st,spear600`.
- It also shares state or declarations with sibling files through `pl080.h, generic.h, spear.h, misc_regs.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("%s:couldn't get clk for gpt\n", __func__);, BUG();, and 1 more` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
