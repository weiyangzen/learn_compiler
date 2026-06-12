# Research: sources/linux/drivers/clk/clk-npcm8xx.c

## Purpose
This driver exposes the NPCM8xx BMC clock tree to the common clock framework as a read-mostly description of hardware state that firmware already programmed. It does not implement clock rate changes for PLLs, muxes, or dividers beyond what the generic read-only helpers provide, so its main job is to register named clock objects and let consumers query current rates.

## Important APIs/Data Structures
The core metadata lives in `struct npcm8xx_clk_pll_data`, `struct npcm8xx_clk_div_data`, and `struct npcm8xx_clk_mux_data`, plus the runtime `struct npcm8xx_clk_pll`. Large static arrays describe PLL registers, mux selector tables, and divider fields. Registration relies on `devm_clk_hw_register_*()` helpers, especially fixed-factor, mux-with-parent-data-table, and divider-parent-hw variants, and publishes a `clk_hw_onecell_data` provider with `devm_of_clk_add_hw_provider()`.

## Control Flow
`npcm8xx_clk_probe()` is reached through an auxiliary device created by the NPCM reset/clock parent. Probe stores the MMIO base, pre-fills the onecell array with `-EPROBE_DEFER`, registers PLLs first, then fixed factor helper clocks, then muxes, then pre-dividers and normal dividers. PLL rate calculation is handled by `npcm8xx_clk_pll_recalc_rate()`, which reads `PLLCON` fields and computes `parent * fbdv / (indv * otdv1 * otdv2)`. After registration, the driver exports all indexed clocks through the OF provider.

## Dependencies
The file depends on the auxiliary bus, MMIO register access, common clock framework helpers, and NPCM-specific DT bindings and auxiliary-device definitions from `soc/nuvoton/clock-npcm8xx.h`. It also depends on boot firmware having already configured sensible PLL and divider values.

## Integration Points
Consumers use the DT clock indices from `dt-bindings/clock/nuvoton,npcm845-clk.h`. The driver integrates with a parent reset/clock block via the auxiliary-device name `reset_npcm.clk-npcm8xx`. Downstream platform code and device-tree consumers see a standard onecell clock provider.

## Risks
The implementation uses a global `clk_base`, which makes the code effectively single-instance. Several dividers are marked read-only, so any mismatch between firmware configuration and Linux expectations cannot be corrected here. PLL recalc assumes divisor fields are non-zero and valid; malformed hardware state would yield bad rates or divide-by-zero exposure if silicon or firmware ever violated those assumptions.

## Test/Build Signals
Build-wise, this is a normal loadable auxiliary driver declared with `module_auxiliary_driver()` and `MODULE_DEVICE_TABLE(auxiliary, ...)`. Runtime signals are mostly registration success or `dev_err_probe()` failures during clock creation. There are no self-tests in the file, so practical validation comes from successful probe, correct clock tree enumeration, and plausible rates observed by consumers.
