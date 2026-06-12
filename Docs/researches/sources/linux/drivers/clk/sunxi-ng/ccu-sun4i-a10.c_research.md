# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun4i-a10.c

## Purpose
This file implements CCU support for two older Allwinner families: sun4i A10 and sun7i A20. It defines a broad legacy clock tree with PLLs, bus clocks, many peripheral/module clocks, phase clocks for MMC, media/display clocks, fixed-factor derivatives, and a shared reset map used by both SoCs.

## Important APIs/data structures
- The clock tree is built from a large mix of `SUNXI_CCU_*` macros, custom `struct ccu_mp` instances, fixed-factor helper clocks, and parent tables.
- `sun4i_sun7i_ccu_clks` is the master list of `ccu_common` pointers reused for both A10 and A20.
- `sun4i_a10_hw_clks` and `sun7i_a20_hw_clks` provide SoC-specific exported clock-index maps.
- `sunxi_a10_a20_ccu_resets`, `sun4i_a10_ccu_desc`, and `sun7i_a20_ccu_desc` define the reset/controller registration surface.

## Control flow
Most of the file is static topology definition. `sun4i_a10_ccu_probe()` performs the active path:
1. Choose the correct descriptor from `of_device_get_match_data()`.
2. Map the MMIO resource.
3. Read/modify/write PLL-audio to force low bias/VCO settings and a 1x divider, reducing audible distortion for SPDIF/I2S.
4. Reprogram the AHB parent to use PLL6 instead of CPU/AXI, avoiding cpufreq-driven instability for AHB consumers like the high-speed timer.
5. Register the clock/reset provider through `devm_sunxi_ccu_probe()`.

## Dependencies
The driver depends on the SUNXI CCU framework, platform MMIO helpers, clock-provider support, and index definitions from `ccu-sun4i-a10.h`. It also depends on device-tree compatibility data to select A10 versus A20 export tables.

## Integration points
Integration is through two compatibles, `allwinner,sun4i-a10-ccu` and `allwinner,sun7i-a20-ccu`, a shared reset map, onecell clock providers for each SoC, and module import of the `SUNXI_CCU` namespace.

## Risks
The probe path contains behavior justified by comments as hardware-specific or undocumented. That makes regression risk high if refactored casually. The file is also large and spans two SoCs with overlapping but not identical exported clock sets, so descriptor/index mismatches are a realistic failure mode.

## Test/build signals
Build signals come from `CONFIG_SUN4I_A10_CCU` and successful linkage of the large static topology. Runtime signals are correct probe on both compatibles, clean audio behavior after PLL-audio conditioning, and stable AHB-dependent peripherals during CPU frequency changes.
