# Research: sources/linux/arch/arm/mach-spear/spear3xx.c

## Purpose
- Provides shared SPEAr3xx platform data for PL022/PL080 peripherals and the common timer bootstrap path.
- The main implementation entry points in this file are `spear3xx_map_io, spear3xx_timer_init`, which anchor the machine-specific boot or power-management sequence.

## Important APIs/Data Structures
- Key C-visible routines are `spear3xx_map_io, spear3xx_timer_init`.
- Important structures or typed globals include `pl022_ssp_controller, pl08x_platform_data, map_desc, clk`.
- Important constants/macros include `pr_fmt(fmt)`.

## Control Flow
- The implementation is organized around `spear3xx_map_io` and then fans out into `spear3xx_timer_init` as initialization or state transitions continue.

## Dependencies
- Direct header dependencies include `linux/amba/pl022.h, linux/amba/pl080.h, linux/clk.h, linux/clk/spear.h, linux/io.h, asm/mach/map.h, pl080.h, generic.h, and 2 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `pl080.h, generic.h, spear.h, misc_regs.h`.

## Integration Points
- It also shares state or declarations with sibling files through `pl080.h, generic.h, spear.h, misc_regs.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("%s:couldn't get clk for gpt\n", __func__);, BUG();, and 1 more` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
