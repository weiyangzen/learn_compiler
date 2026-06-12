# Research: sources/linux/drivers/clk/qcom/gcc-msm8917.c

## Purpose

This file implements the Qualcomm GCC driver for the MSM8917 family and several close derivatives selected at probe time: MSM8917, QM215, MSM8937, MSM8940, and SDM439. It defines the family’s PLLs, root clock generators, branch gates, resets, and graphics/multimedia power domains, then selects the appropriate resource tables and clock overrides for the matched SoC variant. Compared with the MSM8916 driver, this file is more explicitly multi-variant and uses both alpha PLL and legacy PLL building blocks.

## Important APIs and Data Structures

- PLL definitions are split across several Qualcomm clock types:
  - `struct clk_alpha_pll` for `gpll0_sleep_clk_src`, `gpll0_early`, `gpll3_early`, and `gpll4_early`;
  - `struct clk_alpha_pll_postdiv` for post-divider views `gpll0`, `gpll3`, and `gpll4`;
  - `struct clk_pll` plus a vote clock (`struct clk_regmap`) for `gpll6_early` and `gpll6`.
  These objects encode offset layouts, voting bits, VCO tables, and the operations used to program or read back rates.
- `struct parent_map` and `struct clk_parent_data` arrays describe parent muxing against device-tree supplied inputs such as XO, sleep clock, and DSI PLL byte/pixel sources. This file uses index-based DT parents (`DT_XO`, `DT_SLEEP_CLK`, `DT_DSI0PLL`, `DT_DSI1PLL`, and byte variants) instead of the board-clock name pattern used by MSM8916.
- `struct freq_tbl` tables plus `struct clk_rcg2` sources represent the programmable rate plans for serial buses, storage, display, camera, GPU, USB, video, crypto, and debug clocks. Several tables have variant-specific alternatives, for example `ftbl_cpp_clk_src_msm8937`, `ftbl_vfe_clk_src_msm8937`, `ftbl_gfx3d_clk_src_msm8940`, and `ftbl_gfx3d_clk_src_sdm439`.
- `struct clk_branch` objects export most consumer-facing clocks. As in other Qualcomm GCC drivers, they bind enable/halt registers to named peripheral clocks and frequently use `CLK_SET_RATE_PARENT`.
- `struct gdsc` objects model multimedia and GPU power domains. The file defines common domains like `venus_gdsc`, `mdss_gdsc`, `jpeg_gdsc`, `vfe0_gdsc`, `vfe1_gdsc`, and `cpp_gdsc`, plus variant-specific GPU domain layouts such as `oxili_gx_gdsc`, `oxili_gx_gdsc_msm8937`, and `oxili_cx_gdsc`.
- Variant-specific registration arrays (`gcc_msm8917_clocks[]`, `gcc_msm8937_clocks[]`, `gcc_msm8940_clocks[]`) and GDSC lists (`gcc_msm8917_gdscs[]`, `gcc_msm8937_gdscs[]`) provide the actual exported resource set for each compatible.
- `struct qcom_cc_desc` instances (`gcc_msm8917_desc`, `gcc_qm215_desc`, `gcc_msm8937_desc`, `gcc_msm8940_desc`, `gcc_sdm439_desc`) package the per-variant registration choices for probe-time selection.

## Control Flow

Initialization and variant handling are the core logic in this file:

1. `gcc_msm8917_init()` registers the platform driver through `core_initcall`.
2. The device-tree match table selects one of five descriptors by storing a `qcom_cc_desc` pointer in `.data`.
3. `gcc_msm8917_probe()` fetches that descriptor with `of_device_get_match_data(&pdev->dev)`.
4. Before mapping registers, the probe applies variant-specific in-memory overrides:
   - `gcc_qm215_desc` switches `gfx3d_clk_src.parent_map` to `gcc_gfx3d_map_qm215`.
   - `gcc_msm8937_desc` calls `msm8937_clock_override()` and then selects `ftbl_gfx3d_clk_src_msm8937`.
   - `gcc_msm8940_desc` also calls `msm8937_clock_override()` but chooses `ftbl_gfx3d_clk_src_msm8940`.
   - `gcc_sdm439_desc` calls `sdm439_clock_override()`.
5. `qcom_cc_map(pdev, gcc_desc)` creates the regmap for the controller block.
6. `clk_alpha_pll_configure(&gpll3_early, regmap, &gpll3_early_config)` programs GPLL3 using the final variant-adjusted config.
7. `qcom_cc_really_probe(&pdev->dev, gcc_desc, regmap)` performs the actual clock, reset, and GDSC registration.

The override helpers mutate shared static clock objects before registration. `msm8937_clock_override()` changes GPLL3’s configuration and VCO range, adjusts `vcodec0_clk_src` parent wiring, and swaps multiple frequency tables to MSM8937-specific ones. `sdm439_clock_override()` reuses some MSM8937 tables but substitutes an SDM439-specific GPU frequency plan. This means the same C objects back several SoC variants, with probe-time mutation defining the final topology.

## Dependencies

- Qualcomm clock framework components:
  - `clk-alpha-pll.h`
  - `clk-pll.h`
  - `clk-rcg.h`
  - `clk-branch.h`
  - `common.h`
- Power/reset support:
  - `gdsc.h`
  - `reset.h`
  - `linux/reset-controller.h`
- Device-tree bindings:
  - `dt-bindings/clock/qcom,gcc-msm8917.h`
- Generic kernel infrastructure:
  - `linux/platform_device.h`
  - `linux/of.h`
  - `linux/regmap.h`
  - `linux/clk-provider.h`

Unlike `gcc-msm8916.c`, this file depends on DT parent indices rather than registering board clocks locally in probe. It therefore assumes the clock controller node’s clock inputs are correctly provided by the surrounding device tree, including XO, sleep clock, and DSI PLL sources where needed.

## Integration Points

- The match table supports multiple compatibles:
  - `qcom,gcc-msm8917`
  - `qcom,gcc-qm215`
  - `qcom,gcc-msm8937`
  - `qcom,gcc-msm8940`
  - `qcom,gcc-sdm439`
- Peripheral integration spans BLSP1/BLSP2 serial blocks, SDCC, USB HS, MDSS, CAMSS, Venus, GPU/Oxili, crypto, APSS/BIMC, debug/DCC/QDSS, and SMMU/TBU style support clocks. Consumer drivers obtain their clock handles through the IDs exported in `dt-bindings/clock/qcom,gcc-msm8917.h`.
- Reset support is narrower than in `gcc-msm8916.c`: `gcc_msm8917_resets[]` only publishes a small set of block reset controls such as CAMSS micro, MSS, USB/QUSB2 PHY, USB HS, and MDSS.
- Power-domain integration differs by variant. MSM8917 uses an `oxili_gx` domain only, while MSM8937/MSM8940/SDM439 add `oxili_cx` and use the alternate `oxili_gx_gdsc_msm8937` layout. That difference is encoded through the selected `qcom_cc_desc`.

## Risks

- Probe mutates global static clock structures in place. That is pragmatic for a single instantiated GCC device, but it tightly couples variant selection to probe ordering and assumes only one effective hardware variant is active in a kernel instance.
- The registration tables for MSM8917, MSM8937, and MSM8940 are large and similar but not identical. A mistaken ID-to-clock mapping or an omitted entry for one variant could compile cleanly while breaking only one compatible at runtime.
- Variant overrides change both parent maps and frequency tables for shared clocks such as `gfx3d_clk_src`, `vcodec0_clk_src`, `vfe0_clk_src`, and `usb_hs_system_clk_src`. This makes the driver sensitive to any future edits that assume those objects are immutable.
- The probe explicitly configures only `gpll3_early`. Other PLL objects rely on generic registration paths and hardware defaults, so mismatches between expected bootloader state and kernel assumptions could surface as unstable rates or failed enable sequences.
- DT parent indices must match the controller node’s `clocks` property ordering. Because the file uses `.index = DT_*` rather than symbolic clock names for several roots, an incorrect device-tree wiring can break parent selection without any source-level warning here.

## Test/Build Signals

- Successful kernel compilation against the Qualcomm clock framework and `qcom,gcc-msm8917.h` bindings is the primary build-time signal. The file includes complete platform-driver plumbing with `MODULE_DEVICE_TABLE`, `core_initcall`, and `module_exit`.
- Static source signals that support confidence:
  - a single shared `regmap_config` with `max_register = 0x80000`;
  - explicit `qcom_cc_desc` objects per supported compatible;
  - dedicated override helpers that centralize the family-specific mutations.
- Runtime validation requires booting each supported compatible with correct DT clock inputs and checking that dependent peripheral drivers can enable clocks, access the expected GDSCs, and operate across variant-specific paths such as dual-DSI display clocks, GPU clocks, and camera/video pipelines. This source contains no unit tests or self-checking logic.
