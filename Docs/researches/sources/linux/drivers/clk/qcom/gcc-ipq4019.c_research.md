# Research: sources/linux/drivers/clk/qcom/gcc-ipq4019.c

## Purpose
This file implements the Global Clock Controller driver for the Qualcomm IPQ4019 platform. It models the SoC clock tree, exposes clock providers and reset lines to the common clock framework, and adds one platform-specific CPU clock safety hook so APSS rate changes temporarily switch to a known-safe parent.

## Important APIs/Data Structures
- `struct clk_fepll_vco` describes how to extract FEPLL VCO feedback and reference divider fields from a hardware register.
- `struct clk_fepll` wraps `struct clk_regmap_div` and adds FEPLL-specific divider metadata, frequency tables, and optional divider lookup tables.
- `clk_fepll_vco_calc_rate()` reads PLL divider state through `regmap_read()` and reconstructs the VCO rate from `parent_rate`, `REFCLKDIV`, and `FDBKDIV`.
- `clk_cpu_div_determine_rate()`, `clk_cpu_div_set_rate()`, and `clk_cpu_div_recalc_rate()` implement the custom APSS CPU divider logic. They rely on `qcom_find_freq()`, `clk_hw_get_parent_by_index()`, `regmap_update_bits()`, and a fixed `udelay(1)` because the hardware exposes no divider-complete status bit.
- `clk_regmap_clk_div_recalc_rate()` handles other FEPLL-derived outputs, either via a fixed divider or a `clk_div_table`.
- Large `struct clk_rcg2` and `struct clk_branch` definitions model root generators and gate branches for BLSP, USB, PCIe, ESS, SDCC, audio, QPIC, WCSS, and APSS domains.
- `gcc_ipq4019_clocks[]` is the primary exported clock table. `gcc_ipq4019_resets[]` maps reset IDs to register/bit pairs for the reset controller.
- `gcc_ipq4019_desc` packages the regmap config, clock table, and reset table for `qcom_cc_probe()`.

## Control Flow
- Module init uses `core_initcall(gcc_ipq4019_init)` to register a platform driver matching `qcom,gcc-ipq4019`.
- `gcc_ipq4019_probe()` calls `qcom_cc_probe()` to map registers, register all clocks/resets, and publish the provider.
- After successful probe, the driver registers `gcc_ipq4019_cpu_clk_notifier` on `apps_clk_src.clkr.hw.clk`.
- On `PRE_RATE_CHANGE`, `gcc_ipq4019_cpu_clk_notifier_fn()` forces `apps_clk_src` to switch parent index `2`, documented as the safe `fepll500` source, before the APSS clock rate transition proceeds.
- At runtime, framework callbacks on the custom FEPLL clocks recalculate rates from live registers or program the APSS divider by writing the `PLL_DIV` register fields.

## Dependencies
- Linux common clock framework headers and helper types from `clk-provider.h`.
- Qualcomm clock controller helpers from `common.h`, `clk-regmap.h`, `clk-rcg.h`, `clk-branch.h`, and `clk-regmap-divider.h`.
- Reset-controller support from `reset.h` and `<linux/reset-controller.h>`.
- Device tree clock IDs from `dt-bindings/clock/qcom,gcc-ipq4019.h`.
- `regmap`, `math64`, and `delay` APIs for register I/O, 64-bit division, and short settling delays.

## Integration Points
- Consumed by device tree nodes with compatible string `qcom,gcc-ipq4019`.
- Exposes named clocks to downstream Linux drivers for serial, SPI, I2C, USB2/USB3, SDCC, PCIe, audio, crypto, Ethernet switch/ESS, and wireless subsystem blocks.
- Exposes reset controls through the GCC reset map for shared subsystem and peripheral reset sequencing.
- Integrates with the CPU frequency path indirectly through the APSS notifier and custom divider callbacks; this is the one place where this driver adds active sequencing beyond declarative clock registration.

## Risks
- FEPLL rate reconstruction assumes the divider fields are valid and nonzero; there is no defensive handling for malformed register contents such as `refclkdiv == 0`.
- CPU divider programming depends on a fixed `udelay(1)` because the hardware lacks a completion bit. If silicon requires a longer delay or stronger serialization, rate changes could become timing-sensitive.
- The safe-parent logic only handles `PRE_RATE_CHANGE`; if later stages need explicit restoration or error unwinding, that behavior must come from the common clock framework and parent selection logic elsewhere.
- This driver has many manually encoded register offsets, parent maps, and divider tables. Any mismatch with the hardware or DT binding IDs would silently misroute clocks or resets.

## Test/Build Signals
- Build signals are strong: the file is self-contained as a platform clock driver with `MODULE_DEVICE_TABLE`, `MODULE_ALIAS`, `core_initcall`, and a populated `qcom_cc_desc`.
- There are no in-file unit tests or self-checks; correctness is inferred from successful probe, stable clock consumers, and accurate runtime rate behavior.
- Runtime smoke signals would be successful registration through `qcom_cc_probe()`, successful notifier registration, and functional peripheral drivers that can enable and rate-set the exported clocks.
