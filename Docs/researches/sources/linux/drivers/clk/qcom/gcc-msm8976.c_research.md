# Research: sources/linux/drivers/clk/qcom/gcc-msm8976.c

## Purpose

This file implements the Qualcomm Global Clock Controller driver for the MSM8956/MSM8976 family. It models the SoC-wide clock tree exposed by the GCC block, including PLL roots, rate-generating RCGs, gate-only branch clocks, reset lines, and several GDSC power domains for multimedia, camera, video, and GPU hardware. The driver’s role is to translate device-tree clock/reset requests into register operations against the GCC register space and to perform a small amount of SoC-specific setup during probe.

## Important APIs and Data Structures

- `struct clk_pll` and `struct clk_regmap` are used for the root GPLL definitions (`gpll0`, `gpll2`, `gpll3`, `gpll4`, `gpll6`) and their vote-controlled outputs. `gpll0_vote` is marked `CLK_IS_CRITICAL`, making it a foundational parent for much of the tree.
- `struct pll_freq_tbl gpll3_freq_tbl[]` and `struct pll_config gpll3_config` define the single programmed operating point for `gpll3` and the bitfield values written by `clk_pll_configure_sr_hpm_lp()`.
- `struct parent_map`, `struct clk_parent_data`, and some direct `clk_hw *` arrays encode mux topology for the many RCGs. These parent maps are the core data that bind abstract clock parents like `P_GPLL4_GFX3D` or `P_DSI0PLL_BYTE` to hardware mux selector values.
- `struct freq_tbl` tables drive `struct clk_rcg2` instances such as `sdcc1_apps_clk_src`, `gfx3d_clk_src`, camera sources, USB sources, and UART/SPI/I2C application clocks. These tables define the legal frequencies and divisor/M/N settings exported by each source.
- `struct clk_branch` instances represent the leaf and bus gates (`gcc_camss_*`, `gcc_mdss_*`, `gcc_sdcc*`, `gcc_usb_*`, `gcc_oxili_*`, `gcc_venus*`, and many others). They rely on the common Qualcomm branch clock ops from `clk-branch.h`.
- `struct gdsc` instances (`venus_gdsc`, `mdss_gdsc`, `jpeg_gdsc`, `vfe0_gdsc`, `oxili_gx_gdsc`, etc.) describe power domains integrated with the same controller. Notable flags include `VOTABLE` on `oxili_cx_gdsc` and `CLAMP_IO` plus `supply = "vdd_gfx"` on `oxili_gx_gdsc`.
- `static struct clk_regmap *gcc_msm8976_clocks[]`, `static const struct qcom_reset_map gcc_msm8976_resets[]`, and `static struct gdsc *gcc_msm8976_gdscs[]` are the descriptor payload exported through `struct qcom_cc_desc gcc_msm8976_desc`.
- Probe and registration use Qualcomm common-clock helpers from `common.h`: `qcom_cc_map()` to obtain a regmap for the memory resource and `qcom_cc_really_probe()` to register clocks, resets, and GDSCs with the kernel frameworks.

## Control Flow

The file is mostly declarative: it builds a static model of the controller, then binds that model during probe.

1. The top of the file defines PLL roots and voting handles, then parent selector tables for different hardware mux layouts.
2. Large blocks of `freq_tbl` plus `clk_rcg2` definitions describe programmable sources for APSS, BLSP serial engines, camera, display, GPU, SDCC, USB, and video subsystems.
3. `clk_branch` definitions wrap those sources into consumer-visible gates and fabric clocks.
4. GDSC and reset arrays gather power-domain and reset-controller metadata.
5. `gcc_msm8976_probe()` applies the only dynamic logic:
   - If the device tree is compatible with `"qcom,gcc-msm8976-v1.1"`, it mutates `sdcc1_apps_clk_src` to use the alternate `gcc_parent_map_v1_1`, the `ftbl_sdcc1_8976_v1_1_apps_clk_src` rate table, and the matching `clk_init_data`. This is a hardware revision adjustment for SDCC1 source selection.
   - It maps the controller registers with `qcom_cc_map()`.
   - It clears sleep/wakeup cycle fields for the GPU GMEM clock and later clears sleep-cycle fields for the Oxili 3D clock using `regmap_update_bits()`. These are targeted post-reset tuning writes.
   - It programs `gpll3` using `clk_pll_configure_sr_hpm_lp(&gpll3, regmap, &gpll3_config, true)`.
   - It enables the APSS AUX2 clock path by setting `BIT(2)` at register `0x60000`.
   - It hands the completed descriptor plus initialized regmap to `qcom_cc_really_probe()`.
6. Registration is wired through a `platform_driver` matched on `"qcom,gcc-msm8976"` and `"qcom,gcc-msm8976-v1.1"`, installed with `core_initcall()`.

## Dependencies

- Linux clock framework headers: `linux/clk-provider.h` and Qualcomm-specific helper headers `clk-pll.h`, `clk-branch.h`, `clk-rcg.h`.
- Qualcomm clock-controller support in `common.h`, especially the `qcom_cc_desc` contract and probe helpers.
- `linux/regmap.h` for typed register access and the `fast_io` 32-bit `regmap_config`.
- Qualcomm reset and power-domain helpers from `reset.h` and `gdsc.h`.
- Device-tree binding IDs from `dt-bindings/clock/qcom,gcc-msm8976.h`, which must stay aligned with indices used in `gcc_msm8976_clocks[]`, `gcc_msm8976_resets[]`, and `gcc_msm8976_gdscs[]`.

## Integration Points

- Device tree integration is via the `compatible` strings in `gcc_msm8976_match_table`; downstream device nodes request clocks/resets by the binding IDs exported in the dt-binding header.
- Other Linux drivers integrate through the common clock framework after `qcom_cc_really_probe()` registers all `clk_hw` providers from `gcc_msm8976_desc`.
- Reset consumers integrate through the `qcom_reset_map` array exposed by the same descriptor.
- Multimedia/display/camera/GPU power control integrates through the GDSC array, allowing generic power-domain clients to attach to `venus`, `mdss`, `jpeg`, `vfe`, `cpp`, and `oxili` domains.
- The probe-time `regmap_update_bits()` writes mean this driver also performs board-independent hardware bring-up policy for GPU/APSS-related registers, not just passive clock registration.

## Risks

- The driver mutates static clock descriptors in probe for the v1.1 compatibility path. That is normal for a single instance, but it means reuse assumptions are global rather than per-device-instance.
- Binding indices and descriptor array entries must remain perfectly aligned. A mismatch between the dt-binding header and `gcc_msm8976_clocks[]` or reset/GDSC arrays would silently misroute clock or reset IDs.
- The file is heavily table-driven and very large, so copy/paste errors in `freq_tbl`, register offsets, or branch halt registers are a realistic maintenance risk.
- Probe contains hard-coded register writes (`0x60000` and branch sleep-cycle fields) that are minimally self-documenting; changing hardware revisions or refactoring without preserving these writes could produce non-obvious GPU or APSS failures.
- The module description says `"QTI MSM8996 Global Clock Controller"` even though the file targets MSM8956/MSM8976, which is a documentation smell that could mislead maintenance or review.

## Test and Build Signals

- Build-time signal comes from successful compilation against the Qualcomm clock framework and from the dt-binding indices resolving correctly for all array initializers.
- Probe-time success depends on `qcom_cc_map()`, the `regmap_update_bits()` initialization writes, `clk_pll_configure_sr_hpm_lp()` for `gpll3`, and final registration through `qcom_cc_really_probe()`.
- Practical runtime validation would include boot logs for successful GCC probe, clock lookup by consumers of BLSP/camera/display/GPU/video blocks, and power-domain transitions for the declared GDSCs.
- The v1.1-specific SDCC1 path is a distinct validation point because it rewires both parent selection and the frequency table only when the compatible string is `"qcom,gcc-msm8976-v1.1"`.
