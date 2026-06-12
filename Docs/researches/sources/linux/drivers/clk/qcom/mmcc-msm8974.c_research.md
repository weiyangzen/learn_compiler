# Research: sources/linux/drivers/clk/qcom/mmcc-msm8974.c

## Purpose
This file implements the multimedia clock controller for MSM8974 and also carries a reduced MSM8226-compatible configuration. It defines the multimedia PLLs, RCG2 sources, branch gates, reset lines, and GDSC power domains for display, camera, Venus video, OCMEM, and Oxili GPU blocks, then picks the appropriate descriptor from device-tree match data at probe time.

## Important APIs and data structures
- `struct clk_pll mmpll0..mmpll3` and vote clocks `mmpll0_vote`/`mmpll1_vote` provide the main multimedia PLL infrastructure.
- Parent maps and `struct clk_parent_data` arrays describe mux encodings for XO, MMPLLs, GPLLs, HDMI/DSI/EDP clocks, and byte-clock variants.
- Most programmable roots are `struct clk_rcg2` instances. The file is almost entirely table-driven, with `freq_tbl` arrays for AXI, VFE, MDP, JPEG, video codec, byte, EDP, HDMI, VSYNC, and other subsystem clocks.
- `struct gdsc` objects (`venus0_gdsc`, `mdss_gdsc`, `camss_*`, `oxili*`) encode multimedia power domains. The MSM8974 version includes more complete domain coverage than the MSM8226 subset.
- `mmcc_msm8226_clocks[]`/`mmcc_msm8974_clocks[]`, reset maps, and `qcom_cc_desc` instances provide two exported controller descriptions from one source file.
- `msm8226_clock_override()` is the main variant-specific customization hook; it swaps several frequency tables in place for MSM8226.

## Control flow
1. Static initializers build the full clock tree, reset maps, and GDSC descriptions.
2. `mmcc_msm8974_match_table` maps `qcom,mmcc-msm8226` to `mmcc_msm8226_desc` and `qcom,mmcc-msm8974` to `mmcc_msm8974_desc`.
3. `mmcc_msm8974_probe()` fetches the matched descriptor with `of_device_get_match_data()` and maps the register space using `qcom_cc_map()`.
4. For MSM8974, probe programs `mmpll1` and `mmpll3` with `clk_pll_configure_sr_hpm_lp()`.
5. For MSM8226, probe instead calls `msm8226_clock_override()` to replace several shared frequency tables with lower-capability variants before registration.
6. The final registration path is `qcom_cc_really_probe(&pdev->dev, desc, regmap)`, after which clients can consume clocks, resets, and power domains.

## Dependencies
- Qualcomm common clock support from `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`.
- Linux OF, regmap, and common clock framework support.
- DT binding contracts from `dt-bindings/clock/qcom,mmcc-msm8974.h` and `dt-bindings/reset/qcom,mmcc-msm8974.h`.
- External parents named in `clk_parent_data`, including XO, GPLLs, HDMI PLL, DSI PLLs, and EDP clocks.

## Integration points
- Supplies the multimedia clock/reset/power-domain provider used by MSM8974 display, camera, GPU, OCMEM, and Venus drivers.
- Uses one source to serve two different compatibles, so board DTS choice directly changes the registered clock surface and rate tables.
- GDSC definitions connect this driver to generic power-domain management for multimedia islands.
- The driver’s clock names and reset indices are consumed indirectly through DT bindings and by downstream subsystem drivers expecting those providers to exist.

## Risks
- Shared static objects are mutated for MSM8226 through `msm8226_clock_override()`. That keeps the source compact but makes the effective configuration dependent on probe path and assumes no conflicting multi-instance usage.
- The MSM8974 and MSM8226 descriptors expose significantly different inventories. Missing a variant guard when editing tables could register unsupported clocks or omit required ones.
- Multimedia parent chains depend on external PHY/PLL providers; bad parent names or missing providers can surface only at runtime.
- GDSC and reset definitions must remain aligned with hardware and binding enums; off-by-one or offset errors would affect power sequencing or block resets across large subsystems.
- Probe only configures PLLs on the MSM8974 path, so maintainers must preserve the distinction between “needs explicit PLL programming” and “uses alternate tables only.”

## Test/build signals
- Standard kernel module wiring is present: OF match table, platform driver, and module metadata.
- The source offers strong build-time signals through large enum-indexed arrays for clocks, resets, and GDSCs; binding drift typically shows up as compile failures or sparse/warning noise.
- Runtime health is primarily signaled by successful probe on both compatibles and by downstream multimedia drivers acquiring stable rates and power domains.
- No file-local tests are defined; validation is integration-heavy and depends on DT matching, Qualcomm clock framework registration, and successful bring-up of camera/display/video/GPU clients.
