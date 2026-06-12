# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun6i-a31.c

## Purpose
This file implements the main Clock Control Unit driver for Allwinner A31/A31s SoCs. It defines the SoC's PLLs, bus clocks, module clocks, reset lines, exported clock table, and the platform-driver probe path that registers the CCU with the common sunxi-ng framework.

## Important APIs/Data Structures
- `SUNXI_CCU_*` clock-definition macros build most clock objects, including PLLs, muxes, dividers, gates, phase clocks, and composite module clocks.
- `struct ccu_common *sun6i_a31_ccu_clks[]` is the internal registration list consumed by the sunxi CCU core.
- `struct clk_hw_onecell_data sun6i_a31_hw_clks` maps DT binding indices from `ccu-sun6i-a31.h` to the actual `clk_hw` instances exported to consumers.
- `struct ccu_reset_map sun6i_a31_ccu_resets[]` provides reset-controller bit mappings for USB PHY, AHB, APB1, and APB2 peripherals.
- `struct sunxi_ccu_desc sun6i_a31_ccu_desc` packages clocks, exported hardware clocks, and resets for `devm_sunxi_ccu_probe()`.
- `struct ccu_mux_nb sun6i_a31_cpu_nb` is a notifier helper that temporarily bypasses the CPU clock mux to the oscillator during PLL rate changes.

## Control Flow
- Static initialization defines the full clock tree: PLL sources first, then CPU/AXI/AHB/APB buses, then peripheral/module clocks and gate clocks, then the `clk_hw_onecell_data` export table and reset map.
- `sun6i_a31_ccu_probe()` ioremaps the CCU registers, programs hardware into driver-supported modes, then registers the descriptor.
- Probe forces the audio PLL 1x divider to `1`, forces the MIPI PLL into MIPI mode, and forces AHB1 to use PLL6 with a `/3` predivider before any generic registration occurs.
- After `devm_sunxi_ccu_probe()` succeeds, the driver registers a CPU clock mux notifier so CPU PLL changes can reparent safely through the oscillator path.
- The file ends with the OF match table, platform driver, and module metadata.

## Dependencies
- Linux clock/provider, I/O, module, and platform driver infrastructure.
- sunxi-ng CCU helpers from `ccu_common.h`, `ccu_reset.h`, and the specific clock primitive headers such as `ccu_div.h`, `ccu_mux.h`, `ccu_nm.h`, `ccu_nkmp.h`, and `ccu_sdm.h`.
- Local clock/reset index definitions in `ccu-sun6i-a31.h`.
- The generic sunxi CCU core via `devm_sunxi_ccu_probe()` and `ccu_mux_notifier_register()`.

## Integration Points
- Consumed through DT compatible `allwinner,sun6i-a31-ccu`.
- Exports clock IDs expected by `dt-bindings/clock/sun6i-a31-ccu.h` and reset IDs from `dt-bindings/reset/sun6i-a31-ccu.h`.
- Provides clocks to CPU, DRAM, multimedia, USB, audio, display, and peripheral drivers, plus reset lines for those blocks.
- CPU clock-rate changes depend on the notifier registration here; a mismatch between `cpu_clk`, `pll_cpu_clk`, and the notifier would affect cpufreq-style consumers.

## Risks
- Probe hard-codes several hardware modes. If a bootloader or firmware expects different AHB1, MIPI PLL, or audio PLL settings, early reprogramming could expose board-specific issues.
- Comments note unsupported hardware behaviors, such as the MIPI PLL HDMI mode and special audio PLL fractional behavior; unsupported consumers may see naming/rate mismatches.
- The file is very table-heavy. Index drift between `sun6i_a31_hw_clks`, reset maps, and the header's clock IDs is a real maintenance risk.
- CPU clock safety depends on notifier registration occurring after successful CCU registration; changes in that sequencing could destabilize rate transitions.

## Test/Build Signals
- Compile-time signals include successful expansion of the many `SUNXI_CCU_*` macros, valid references to all binding IDs, and successful linkage of the platform driver.
- Runtime probe success requires register mapping, register writes for the three forced modes, successful `devm_sunxi_ccu_probe()`, and notifier registration.
- Device-tree integration is signaled by binding against `allwinner,sun6i-a31-ccu` and by consumers resolving exported indices from the onecell clock table.

