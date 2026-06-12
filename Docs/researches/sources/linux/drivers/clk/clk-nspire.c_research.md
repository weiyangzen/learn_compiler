# Research: sources/linux/drivers/clk/clk-nspire.c

## Purpose
This file provides very early OF clock setup for TI-Nspire platforms by decoding a SoC register into a base oscillator clock and an AHB divider clock. The clocks are modeled as fixed-rate and fixed-factor outputs derived from a single configuration register, not as a dynamic clock controller.

## Important APIs/Data Structures
`struct nspire_clk_info` carries the decoded base clock, CPU ratio, and AHB ratio. The two decoder helpers, `nspire_clkinfo_cx()` and `nspire_clkinfo_classic()`, interpret the register format for CX and classic hardware. Registration uses `clk_hw_register_fixed_rate()`, `clk_hw_register_fixed_factor()`, and `of_clk_add_hw_provider()`, all triggered by `CLK_OF_DECLARE()` early-init hooks.

## Control Flow
Boot-time OF matching invokes one of the `CLK_OF_DECLARE()` callbacks. `nspire_clk_setup()` or `nspire_ahbdiv_setup()` maps the node register with `of_iomap()`, reads one word, unmaps it, decodes the value through the hardware-specific helper, optionally reads `clock-output-names`, and registers the resulting fixed clock. The base-clock path also logs the computed base, CPU, and AHB MHz figures with `pr_info()`.

## Dependencies
The code depends on early device-tree clock declarations, MMIO access through OF address helpers, and the common clock framework. There is no platform driver, no regmap, and no runtime power-management involvement.

## Integration Points
Integration is entirely device-tree driven through compatible strings such as `lsi,nspire-cx-clock` and `lsi,nspire-cx-ahb-divider`. Other drivers consume the exported providers by phandle once these early declarations run.

## Risks
All behavior hinges on one opaque hardware register encoding. If the decode tables are wrong for a board revision, the entire derived clock tree is wrong and Linux has no corrective path. Error handling is intentionally minimal because this runs in early init, so failed mappings simply result in the provider not appearing.

## Test/Build Signals
Build integration is through `CLK_OF_DECLARE()` rather than module init, which is the key signal that this code must work during early clock discovery. Runtime verification is mostly the presence of the provider and the diagnostic `TI-NSPIRE Base/CPU/AHB` log line. The file contains no explicit tests.
