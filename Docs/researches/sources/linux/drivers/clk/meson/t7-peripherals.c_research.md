# Research: sources/linux/drivers/clk/meson/t7-peripherals.c

## Purpose
This file declares the Amlogic T7 peripheral clock controller and publishes a broad non-PLL clock tree for the SoC. Compared with S4, it focuses on T7-specific domains such as DSPA/DSPB, Anakin, MIPI CSI/ISP, RMII, multiple SPICC instances, AO PWM blocks, and a large set of system peripheral bus gates.

## Important APIs/Data Structures
The file is built around `struct clk_regmap` instances with mux, divider, and gate payloads, plus `meson_clk_dualdiv_data` for the RTC/CEC 32 kHz style blocks. Macros `T7_COMP_SEL`, `T7_COMP_DIV`, `T7_COMP_GATE`, and `T7_SYS_PCLK` compress repetitive declarations. The exported topology is captured in `t7_peripherals_hw_clks[]`, indexed by `CLKID_*` values from `amlogic,t7-peripherals-clkc.h`, and described to the generic probe helper through `t7_peripherals_data`.

## Control Flow
Like other Meson controller description files, control flow is mostly declarative. Composite clocks are assembled as parent selector + divider + gate chains, sometimes doubled and then muxed between two lanes for redundancy or glitch-free switching. The platform driver binds `amlogic,t7-peripherals-clkc` and hands the static clock array to `meson_clkc_mmio_probe`, which performs registration and OF provider setup.

## Dependencies
It depends on the Linux clock framework, OF/platform code, Meson regmap helpers, the dual-divider implementation, and `meson-clkc-utils.h`. The actual behavior of individual nodes comes from shared ops such as `clk_regmap_mux_ops`, `clk_regmap_divider_ops`, `clk_regmap_gate_ops`, and `meson_clk_dualdiv_ops`.

## Integration Points
DT consumers use the clock IDs defined in `amlogic,t7-peripherals-clkc.h`, while parent names such as `gp0`, `gp1`, `hifi`, `mpll*`, `fdiv*`, `xtal`, and `vid_pll0` tie this controller to the separate T7 PLL provider and board-supplied input clocks. Subsystems like GPU, DSP, MIPI, Ethernet, storage, and PWM blocks depend on these exported clocks being named and ordered exactly as expected by DTS.

## Risks
The driver is a large register description with many parallel composite paths, so off-by-one errors in parent tables or shift fields are a major maintenance risk. Some muxes use hardware value tables, such as the RMII parent selector, and incorrect tables would select disconnected inputs. Because many downstream clocks are leaf gates for critical subsystems, subtle description errors are more likely to appear as device probe failures or unstable media/display behavior than as obvious clock-framework faults.

## Test/Build Signals
Build success depends on the Meson support objects and T7 DT binding header being present. Runtime checks include successful probe for `amlogic,t7-peripherals-clkc`, correct enumeration of all `CLKID_*` entries in `clk_summary`, and plausible rates on representative outputs like `dspa`, `mipi_isp`, `mali`, `eth_rmii`, `sd_emmc_*`, and AO PWM clocks. Consumer device stability is the strongest integration signal because this file mainly supplies clock topology rather than procedural logic.
