# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-armada-xp.c

## Purpose

This file implements Armada XP and related 98DX pinctrl support on top of the MVEBU core. It handles Armada XP variants mv78230, mv78260, mv78460 and 98DX3236/3336/4251-style devices, including variant-specific mux tables, GPIO ranges, and suspend/resume restoration of MPP registers.

## Important APIs/data structures

- `armada_xp_mpp_modes[]` describes the 49-pin or 67-pin Armada XP MPP table.
- `mv98dx3236_mpp_modes[]` describes the 33-pin 98DX table.
- `enum armada_xp_variant` provides masks for Armada XP and 98DX variants.
- `armada_xp_pinctrl_of_match[]` maps compatible strings to variant masks.
- Variant-specific `mvebu_mpp_ctrl` and `pinctrl_gpio_range` arrays select control length and GPIO exposure.
- `armada_xp_pinctrl_suspend()` and `armada_xp_pinctrl_resume()` save and restore raw MPP registers in `mpp_saved_regs`.
- `armada_xp_pinctrl_probe()` selects the correct tables and delegates to `mvebu_pinctrl_simple_mmio_probe()`.

## Control flow

Probe reads the match-data variant and switches over it. Armada XP variants use the common `armada_xp_mpp_modes[]` table but trim `soc->nmodes` to the chosen control range, while 98DX variants switch to `mv98dx3236_mpp_modes[]`. The driver allocates enough save slots for the active MPP register count, stores the selected SoC info in platform data, and lets the MVEBU MMIO helper map registers and register pinctrl. Suspend reads each 32-bit MPP register from control data base; resume writes the saved values back.

## Dependencies

The file depends on platform, OF/property, clk header inclusion, bitops, MMIO, and `pinctrl-mvebu.h`. It uses direct MMIO through `mvebu_mmio_mpp_ctrl` and assumes the generic control data created by `mvebu_pinctrl_simple_mmio_probe()` is present before suspend.

## Integration points

DT compatible strings select the exact variant. Consumers use MVEBU pinctrl DT properties, and GPIO consumers use variant-specific ranges: mv78230 exposes 49 GPIOs, mv78260/mv78460 expose 67, and 98DX exposes 32. PM integration uses the platform driver's legacy `.suspend` and `.resume` callbacks.

## Risks

`mpp_saved_regs` is a global pointer, so multiple instances would share suspend storage. The 98DX3336 variant enum exists and is handled in the probe switch, but no explicit compatible entry appears in this file. Mode trimming relies on contiguous low-numbered modes matching the hardware control range. Suspend/resume assumes `platform_get_drvdata()` returns the SoC info after the helper has overwritten driver data.

## Test/build signals

Build signals include successful references to `DIV_ROUND_UP`, `readl/writel`, and MVEBU helpers. Runtime signals include correct table selection per compatible, successful MMIO mapping, expected GPIO range counts, variant-filtered 98DX-only functions, and suspend/resume preserving mux state across a power-management cycle.
