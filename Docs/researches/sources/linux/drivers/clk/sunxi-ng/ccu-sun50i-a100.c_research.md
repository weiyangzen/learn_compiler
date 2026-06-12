# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-a100.c

## Purpose
This is the main CCU driver for the Allwinner A100. It models the SoC’s PLLs, CPU and bus roots, media and peripheral module clocks, bus gates, reset map, and the probe-time PLL/USB conditioning needed before the generic CCU framework can safely own the block.

## Important APIs/data structures
- Major clock objects include `pll_cpux_clk`, `pll_ddr0_clk`, `pll_periph0_clk`, `pll_periph1_clk`, `pll_gpu_clk`, `pll_video[0-3]_clk`, `pll_com_clk`, `pll_audio_clk`, and many derived fixed-factor clocks.
- Root and module clocks are declared with the SUNXI CCU factor macros plus custom parent tables for buses, NAND/SPI, multimedia, and audio.
- Export/registration structures are `sun50i_a100_ccu_clks`, `sun50i_a100_hw_clks`, `sun50i_a100_ccu_resets`, and `sun50i_a100_ccu_desc`.
- Notifier structures `sun50i_a100_pll_cpu_nb` and `sun50i_a100_cpu_nb` coordinate safe CPU PLL rate changes.

## Control flow
`sun50i_a100_ccu_probe()` is the operational core:
1. Map the MMIO resource.
2. Iterate `sun50i_a100_pll_regs` to set lock-enable and enable bits for all PLLs.
3. Program a spread-spectrum pattern and enable SDM on `pll-periph1` for EMI compliance.
4. Force video PLL output dividers to zero.
5. Force the audio PLL `m1/m0` combination to the modeled value.
6. Force OHCI 12 MHz clock mux fields to a known-valid source.
7. Register clocks/resets through `devm_sunxi_ccu_probe()`.
8. Register PLL and mux notifiers so CPU rate changes can gate and reparent safely.

## Dependencies
The file depends on the SUNXI CCU framework, generic clock framework, MMIO helpers, platform-driver core, and local bindings from `ccu-sun50i-a100.h`.

## Integration points
Integration is through the device-tree compatible `allwinner,sun50i-a100-ccu`, the onecell clock provider indexed by dt-bindings, reset-controller export, and the notifier hooks that integrate this CCU with dynamic CPU frequency changes.

## Risks
This driver contains multiple hardware-policy decisions beyond plain registration. EMI-related SDM programming, USB mux forcing, and notifier behavior are all correctness-sensitive. If any modeled assumption about PLL divider semantics is wrong, the effect can cascade into many downstream clocks because so much of the A100 tree fans out from shared PLL roots.

## Test/build signals
Build signals come from `CONFIG_SUN50I_A100_CCU` and successful linkage against the shared CCU framework. Runtime signals include successful probe, stable CPU rate changes through notifier handling, correct USB OHCI clock sourcing, and functional peripheral/media subsystems that depend on the programmed PLL roots.
