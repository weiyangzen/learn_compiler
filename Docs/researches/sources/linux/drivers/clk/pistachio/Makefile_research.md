# Research: sources/linux/drivers/clk/pistachio/Makefile

## Purpose
Kbuild manifest for the Pistachio common clock implementation.

## Important APIs/Data Structures
- `obj-y += clk.o`
- `obj-y += clk-pll.o`
- `obj-y += clk-pistachio.o`

## Control Flow
There is no runtime control flow. Once the directory is selected, Kbuild always includes the provider helpers, PLL code, and SoC-specific clock-tree description.

## Dependencies
`clk-pistachio.o` depends on the registration helpers from `clk.o` and the PLL registration logic from `clk-pll.o`.

## Integration Points
This file turns the Pistachio Kconfig selection into the three objects that collectively provide the DT clock providers for the SoC.

## Risks
The directory has no per-feature granularity, so any API mismatch between the three files becomes a build or link failure for all Pistachio configurations.

## Test/Build Signals
A `COMMON_CLK_PISTACHIO=y` build is sufficient to verify that the helper, PLL, and SoC-specific objects still match.
