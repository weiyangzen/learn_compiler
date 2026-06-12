# Research: sources/linux/drivers/clk/qcom/gpucc-sm6350.c

## Purpose
This driver registers the SM6350 GPU clock controller, labeled as the LAGOON GPU_CC driver. It provides two Fabia PLLs, graphics and GMU roots, CRC support, ACD-related clocks, and CX/GX GDSCs for a mid-generation GPU block.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are Fabia PLLs configured locally in probe.
- `crc_div` is exported through `gpu_cc_sm6350_hws`, showing this driver publishes an internal fixed-factor hardware clock in addition to regular `clk_regmap` clocks.
- `gpu_cc_sm6350_clocks` includes ACD clocks, CX/GX graphics paths, GMU clocks, CXO branches, and PLLs.
- `gpu_cx_gdsc` and `gpu_gx_gdsc` model the two power domains; GX uses `CLAMP_IO | POLL_CFG_GDSCR`.
- `gpu_cc_sm6350_desc` exports both `clk_hws` and `clks`.

## Control flow
The file declares the topology statically and registers the driver manually with `core_initcall()` rather than using `module_platform_driver()`. `gpu_cc_sm6350_probe()` maps registers, programs both Fabia PLLs, computes a combined wake/sleep bitmask for `gpu_cc_cx_gmu_clk`, writes that value into the GMU branch register, and finally calls `qcom_cc_really_probe()`. Module exit unregisters the platform driver.

## Dependencies
- Linux clock-provider, platform, module, and regmap APIs.
- Qualcomm common CC support plus Fabia PLL, branch, RCG, GDSC, and reset helpers.
- Device-tree bindings from `dt-bindings/clock/qcom,gpucc-sm6350.h`.

## Integration points
- Device tree must provide `qcom,sm6350-gpucc`.
- The exported `GPU_CC_CRC_DIV` hardware clock is an integration point for consumers needing the divider without a full `clk_regmap`.
- Consumers of ACD, graphics, GMU, and CXO clocks bind through the dt-binding IDs.
- Power management integrates via CX/GX GDSCs; reset handling appears to be internal to GDSC state rather than exported in the descriptor.

## Risks
- The nonstandard registration style (`core_initcall`) changes init ordering relative to most other GPUCC drivers and could matter during early boot.
- The descriptor lacks a reset table even though `reset.h` is included; reset management may be incomplete or external.
- Manual bitmask assembly for GMU wake/sleep fields increases maintenance burden compared with helper APIs.
- The combination of exported hardware clocks and regular clocks raises the chance of mismatched consumer expectations.

## Test/build signals
- Build signal: explicit init/exit functions and GPL v2 licensing distinguish this file from simpler module-only drivers.
- Runtime signal: successful probe requires mapping, dual Fabia PLL programming, GMU wake/sleep tuning, and registration.
- The LAGOON module description is a signal that this file may be used by platform naming outside the SM6350 product number.
