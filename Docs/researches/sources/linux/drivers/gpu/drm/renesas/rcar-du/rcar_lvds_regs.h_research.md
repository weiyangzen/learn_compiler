# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_lvds_regs.h

## Purpose
This header defines the R-Car LVDS register offsets and bit fields consumed by the LVDS bridge driver.

## Important APIs and Data Structures
There are no functions or structs. Register groups include control registers `LVDCR0` and `LVDCR1`, PLL register `LVDPLLCR`, control-signal routing `LVDCTRCR`, channel routing `LVDCHCR`, D3/E3 stripe control `LVDSTRIPE`, D3/E3 PLL/clock output support `LVDSCR`, and divider control `LVDDIV`.

## Control Flow
The file has no executable flow. The LVDS driver uses these constants to build ordered MMIO writes during PLL setup, bridge enable, bridge disable, and dual-link configuration.

## Dependencies
It is a pure macro header. It relies on callers having common kernel bit macros available where needed.

## Integration Points
`rcar_lvds.c` uses nearly every macro here to map bus format, lane order, PLL source, PLL divisors, and stripe mode into hardware writes.

## Risks
Several bit names are reused across SoC generations with different meanings, such as `LVDCR0_PWD` for Gen3 and `LVDCR0_BEN` for Gen2 sharing the same bit. Extended PLL fields are D3/E3-specific and must not be applied to simple PLL hardware.

## Test and Build Signals
Compile coverage through `rcar_lvds.c` catches spelling and macro availability. Runtime evidence is correct LVDS output, clock lock, dual-link striping, and no regressions across Gen2, Gen3, and D3/E3 variants.
