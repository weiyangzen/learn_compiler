# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-v3s.c

## Purpose
This file is the main CCU description and probe driver for the Allwinner V3/V3s clock control unit. It declares the PLLs, bus clocks, module clocks, reset mappings, hardware clock table, and the platform probe path that publishes them to the common clock framework.

## Important APIs/Data Structures
- `SUNXI_CCU_*` macros instantiate concrete CCU clock objects such as `pll_cpu_clk`, `cpu_clk`, `ahb1_clk`, `de_clk`, and many bus/module gates.
- `sun8i_v3s_ccu_clks[]` and `sun8i_v3s_hw_clks` map internal CCU objects to exported clock IDs.
- `sun8i_v3s_ccu_resets[]` and `sun8i_v3_ccu_resets[]` define reset register/bit mappings.
- `sun8i_v3s_ccu_desc` and `sun8i_v3_ccu_desc` package clocks and resets for `devm_sunxi_ccu_probe`.

## Control Flow
- Static initialization builds PLLs, muxes, dividers, gates, and phase clocks from register layouts.
- `sun8i_v3s_ccu_probe()` selects the SoC-specific descriptor from `of_device_get_match_data()`, maps registers, then performs hardware fixups before generic registration.
- Probe forces PLL audio 1x divider bits to `1`.
- Probe also rewrites DE and TCON parents so both come from the video PLL, matching the comment that both blocks must share a parent.
- Final registration is delegated to `devm_sunxi_ccu_probe()`.

## Dependencies
- Linux clock/provider, OF, platform, and MMIO helpers.
- Local CCU helpers from `ccu_common.h`, `ccu_reset.h`, and the divisor/mux/gate/PLL helper headers.
- ID definitions from `ccu-sun8i-v3s.h`.

## Integration Points
- Bound by the `allwinner,sun8i-v3-ccu` and `allwinner,sun8i-v3s-ccu` compatibles.
- Exports clocks and resets to downstream device-tree consumers through the generic SUNXI CCU registration path.
- Relies on the common CCU lock, reset controller support, and individual `clk_ops` implementations from the helper files.

## Risks
- Probe writes parent-selection and PLL divider bits unconditionally; incorrect assumptions about boot firmware state or derivative hardware could change active clocking early.
- A mismatch between the enumerated `CLK_*` IDs and `hw_clks` population would silently misroute consumers.
- Shared-parent constraints for DE/TCON are enforced in probe, so later parent changes by consumers could still break display coupling.

## Test/Build Signals
- Build signal is successful compilation under the SUNXI CCU subsystem with the expected helper headers and dt-binding IDs.
- Runtime signals are successful platform bind, usable exported clocks/resets, and working display/audio paths after the probe fixups.
- Failures would show up as probe errors from register mapping or from `devm_sunxi_ccu_probe()`.
