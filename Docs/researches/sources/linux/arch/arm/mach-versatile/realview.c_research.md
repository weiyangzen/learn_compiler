# Research: sources/linux/arch/arm/mach-versatile/realview.c

## Purpose
- Contains ARM machine support logic for `realview.c` within `sources/linux/arch/arm/mach-versatile`.
- It is keyed to DT compatibles or registration strings such as `arm,realview-eb, arm,realview-pb1176, arm,realview-pba8, arm,realview-pbx`.

## Important APIs/Data Structures
- The machine descriptor wires `.dma_zone_size	= SZ_256M, .dt_compat	= realview_dt_platform_compat, .l2c_aux_val = 0x0, .l2c_aux_mask = ~0x0`.

## Control Flow
- Boot reaches this file through the machine descriptor, which registers `.dma_zone_size	= SZ_256M, .dt_compat	= realview_dt_platform_compat, .l2c_aux_val = 0x0, .l2c_aux_mask = ~0x0` for the ARM machine lifecycle.
- Device-tree matching or platform registration is anchored by `arm,realview-eb, arm,realview-pb1176, arm,realview-pba8, arm,realview-pbx`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `asm/mach/arch.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `DT_MACHINE_START(REALVIEW_DT, "ARM RealView Machine (Device Tree Support)")`, DT matching against `arm,realview-eb, arm,realview-pb1176, arm,realview-pba8, arm,realview-pbx`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
