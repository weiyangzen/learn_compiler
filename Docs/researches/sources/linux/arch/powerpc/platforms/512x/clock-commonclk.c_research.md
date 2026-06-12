# Research: sources/linux/arch/powerpc/platforms/512x/clock-commonclk.c

## Purpose
This file is the MPC512x common clock framework provider. It detects the SoC variant, derives core clock ratios from hardware registers and device-tree properties, registers public clocks through `of_clk_add_provider()`, and supplies fallback aliases for older drivers and DTs.

## Important APIs/Data Structures
`clks[]` and `clk_data` hold the exported/public clock tree. `clkregs` maps the CCM register block. Helpers such as `mpc512x_clk_fixed()`, `mpc512x_clk_divider()`, `mpc512x_clk_gated()`, and `mpc512x_clk_muxed()` wrap common-clk registration. `struct mclk_setup_data` describes PSC/MSCAN/SPDIF/OUTCLK subtrees.

## Control Flow
`mpc5121_clk_init()` maps the clock controller, determines the SoC, presets all clock slots to `-ENODEV`, creates a dummy clock, builds the tree in `mpc512x_clk_setup_clock_tree()`, registers the OF provider, then enables migration and backward-compatibility paths. The tree setup starts from REF/SYS/CSB/IPS and expands into PSC, DIU, PCI, SDHC, MBX, USB, and external input clocks. Backward compatibility walks compatible DT nodes and registers `clkdev` aliases where OF clock specs are missing.

## Dependencies
Depends on common-clk core, OF address/clock lookup, MPC512x CCM register definitions from `asm/mpc5121.h`, and public clock IDs from `dt-bindings/clock/mpc512x-clock.h`.

## Integration Points
`mpc512x_init()` in shared code calls `mpc5121_clk_init()`. Peripheral drivers consume the registered OF clocks or legacy `clkdev` aliases such as `ipg`, `mclk`, `per`, `ips`, `sys`, and `ref`.

## Risks
Clock derivation mixes DT-provided frequencies with live register state, so incorrect bootloader setup or stale DT data can skew rates. Several paths intentionally preserve legacy behavior, which increases complexity. NFC-on-5125 is explicitly unimplemented and returns `-ENOTSUPP`.

## Test/Build Signals
Build signals are the heavy use of `clk_register_*()`, `of_clk_add_provider()`, and compatibility alias registration. Runtime signals include notices when DT clock specs are missing, warnings for mismatched calculated versus DT bus rates, and DIU/pixel-clock diagnostics.
