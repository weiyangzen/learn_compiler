# Research: sources/linux/drivers/clk/qcom/camcc-sdm845.c

## Purpose
This file implements the Qualcomm camera clock controller driver for the SDM845 platform. Its job is to describe the CAM_CC clock tree, program the camera PLLs, expose branch and root clocks to the common clock framework, and register camera power domains through GDSCs so camera subsystems can be clocked and power-gated coherently.

## Important APIs/Data Structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` model four FABIA PLLs and their even outputs. `cam_cc_pll0` through `cam_cc_pll3` are the high-frequency sources that feed most camera clocks.
- `struct clk_rcg2` instances model root clock generators for functional domains such as BPS, CCI, CSI PHY timers, ICP, IFE, IPE, JPEG, LRME, and MCLK outputs. Many use `clk_rcg2_shared_ops` rather than plain `clk_rcg2_ops`.
- `struct freq_tbl` tables define legal rates and parent selections per RCG. This is the main encoding of hardware-supported performance points.
- `cam_cc_parent_map_*` and `cam_cc_parent_data_*` arrays map logical parent ids to hardware mux values and parent handles.
- `struct clk_branch` entries expose gate-only clocks derived from the RCGs.
- `struct gdsc` instances define the camera power domains: `bps_gdsc`, `ipe_0_gdsc`, `ipe_1_gdsc`, `ife_0_gdsc`, `ife_1_gdsc`, and the shared `titan_top_gdsc`.
- `struct qcom_cc_desc cam_cc_sdm845_desc` is the aggregate descriptor consumed by the Qualcomm clock-controller helper layer.
- Core helper APIs are `qcom_cc_map()`, `clk_fabia_pll_configure()`, and `qcom_cc_really_probe()`.

## Control Flow
1. Static data declares the complete clock topology: PLLs, post-dividers, parent maps, rate tables, RCGs, branch gates, and GDSCs.
2. Several RCGs intentionally use `clk_rcg2_shared_ops`. The in-file comment explains that these clocks must switch to XO on disable so camera memories can power down cleanly.
3. The probe entrypoint `cam_cc_sdm845_probe()` maps the CAM_CC register block with `qcom_cc_map()`.
4. Probe then fills a temporary `struct alpha_pll_config` repeatedly and programs four PLLs with platform-specific `l` and `alpha` values via `clk_fabia_pll_configure()`.
5. After PLL programming, probe registers all clocks and GDSCs through `qcom_cc_really_probe()`, which hands the topology to the common clock and generic power-domain infrastructure.
6. Matching is driven by the single OF compatible `"qcom,sdm845-camcc"` and a `module_platform_driver()` wrapper.

## Dependencies
- Linux common clock framework headers and Qualcomm clock helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, and `gdsc.h`.
- DT clock ids from `dt-bindings/clock/qcom,camcc-sdm845.h`.
- Register access through `regmap`; the descriptor’s `regmap_config` sets 32-bit registers, stride 4, and `max_register = 0xd004`.
- Qualcomm CAMSS consumers depend on the exported clocks and power domains being indexed consistently with the DT binding.

## Integration Points
- Registers as a platform driver named `sdm845-camcc`.
- Exposes a large `cam_cc_sdm845_clocks[]` array to downstream camera blocks such as BPS, ICP, IFE, IPE, JPEG, LRME, and sensor MCLK consumers.
- Exposes GDSCs so camera runtime power management can sequence `titan_top` and its children.
- Uses `CLK_SET_RATE_PARENT` on many clock sources, so rate changes can propagate upward into PLL outputs instead of stopping at the local mux/divider.

## Risks
- PLL programming is done imperatively in probe with a reused temporary config object. If a future edit forgets to reset a field between PLLs, configuration can silently drift.
- Shared RCG behavior is hardware-specific. Replacing `clk_rcg2_shared_ops` with normal ops could break graceful memory power-down on disable paths.
- The driver does not expose reset maps, so reset sequencing must be handled elsewhere; integration assumptions around reset ownership are implicit.
- `max_register` and individual clock offsets are tightly coupled to the hardware layout. A wrong offset typically fails only at runtime.
- Parent maps and frequency tables are manually curated; a mismatch between parent id, mux value, and rate table entry can yield clocks that appear registered but program the wrong source.

## Test/Build Signals
- Build signal: the file is a normal kernel platform driver with `MODULE_DEVICE_TABLE(of, ...)` and `module_platform_driver(...)`; compile success depends on the Qualcomm clock helper types and the SDM845 DT binding header staying aligned.
- Probe-time signal: success requires `qcom_cc_map()` to map the CAM_CC region and `qcom_cc_really_probe()` to register the descriptor without regmap or clock topology errors.
- Functional signal: correct operation depends on PLL programming via `clk_fabia_pll_configure()` and on shared-RCG disable behavior for camera-memory shutdown.
- There are no file-local tests or self-checks; confidence comes from successful kernel build, DT binding compatibility, and runtime camera bring-up on SDM845 hardware.
