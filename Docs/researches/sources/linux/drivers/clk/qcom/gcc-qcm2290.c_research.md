# Research: sources/linux/drivers/clk/qcom/gcc-qcm2290.c

## Purpose
This driver models the Global Clock Controller (GCC) block for the Qualcomm QCM2290 SoC. It exposes register-backed clock providers, reset lines, and power domains for camera, display-adjacent, GPU, QUPV3, SDCC, USB3, video, and MMU/TBU vote domains through the common Qualcomm clock controller framework.

## Important APIs/Data Structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define the root GPLL clocks. The file declares a large PLL set (`gpll0`, `gpll1`, `gpll3`..`gpll11`) plus read-only postdiv outputs such as `gpll0_out_aux2`, `gpll3_out_main`, `gpll6_out_main`, `gpll8_out_main`, and `gpll9_out_main`.
- `struct clk_rcg2` instances provide programmable roots for peripheral domains, including camera subclocks, GP clocks, PDM, QUPV3 serial engines, SDCC, USB, and Venus/video sources.
- `struct clk_branch` instances gate almost all consumer-visible clocks after their source selection. The file exports these through `gcc_qcm2290_clocks[]`, which is the primary registration table for the driver.
- `struct clk_regmap_div gcc_usb30_prim_mock_utmi_postdiv` and `gcc_disp_gpll0_clk_src` show that the file also uses simple divider-backed regmap clocks where a branch alone is not enough.
- `struct gdsc` objects model power domains such as `gcc_camss_top_gdsc`, `gcc_usb30_prim_gdsc`, `gcc_vcodec0_gdsc`, `gcc_venus_gdsc`, and several votable MMU TBU domains. `gcc_qcm2290_gdscs[]` is the export table.
- `struct qcom_reset_map gcc_qcm2290_resets[]` maps block reset controller offsets for camera, GPU, QUPV3, SDCC, USB, Venus, and video blocks.
- `struct clk_rcg_dfs_data gcc_dfs_clocks[]` marks the six `gcc_qupv3_wrap0_sX_clk_src` roots as DFS-enabled serial-engine clocks.
- `struct qcom_cc_desc gcc_qcm2290_desc` binds the regmap configuration, clocks, resets, and GDSCs into the descriptor consumed by the common probe helpers.

## Control Flow
The file is mostly static data definition followed by a small probe path:
1. `gcc_qcm2290_init()` registers a `platform_driver` during `subsys_initcall`.
2. Device-tree match on `"qcom,gcc-qcm2290"` routes the platform device into `gcc_qcm2290_probe()`.
3. `gcc_qcm2290_probe()` maps the controller registers with `qcom_cc_map()`.
4. The probe registers DFS support for the six QUPV3 serial-engine RCGs with `qcom_cc_register_rcg_dfs()`.
5. The probe explicitly programs four PLLs with SoC-specific alpha PLL tables: `gpll10`, `gpll11`, `gpll8`, and `gpll9`.
6. `qcom_cc_really_probe()` publishes the full clock/reset/power-domain descriptor to the common clock framework.

Most runtime behavior after probe is declarative: client drivers request IDs from the DT binding header, the common clk/regmap helpers perform enable, disable, rate, and parent operations using the structures defined here.

## Dependencies
- Linux common clock framework headers and Qualcomm clock helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT binding IDs from `dt-bindings/clock/qcom,gcc-qcm2290.h`; the array indexes in `gcc_qcm2290_clocks[]`, `gcc_qcm2290_resets[]`, and `gcc_qcm2290_gdscs[]` must stay aligned with that header.
- Regmap-backed register access via `qcom_cc_map()` and the local `gcc_qcm2290_regmap_config` (`32-bit` registers, stride `4`, max register `0xc7000`, `fast_io = true`).

## Integration Points
- Device tree compatibility: `"qcom,gcc-qcm2290"`.
- Clock consumers integrate through exported IDs for camera, USB3, SDCC, QUPV3 serial engines, video/Venus, GPU-related gating, and GPLL roots.
- Reset consumers integrate through the exported reset map offsets.
- Power-domain consumers integrate through the GDSC entries, especially camera, USB30, Venus/VCodec, and HLOS vote MMU/TBU domains.
- DFS integration is limited to the QUPV3 wrap0 serial-engine roots, so serial clients can participate in dynamic frequency scaling through the common Qualcomm DFS helpers.

## Risks
- The file has a very large static inventory; index drift between the DT binding header and the registration arrays would silently miswire clocks or resets.
- Only four PLLs are explicitly configured in probe. That suggests the remaining PLLs rely on boot firmware or fixed hardware defaults, which can be fragile if firmware expectations change.
- The camera/video section is dense and includes multiple similarly named branches and sources (`tfe`, `csid`, `cphy`, `mclk`, `venus`, `vcodec`). Refactoring mistakes here are likely to compile cleanly but break a single multimedia path.
- The driver exposes votable MMU/TBU GDSCs. Those are integration-sensitive because a wrong offset or flag can affect interconnect or SMMU availability rather than a single peripheral clock.

## Test/Build Signals
- The source uses standard kernel registration patterns (`MODULE_DEVICE_TABLE`, `subsys_initcall`, `module_exit`) and should build as a normal Qualcomm GCC platform driver when the matching Kconfig is enabled.
- There are no self-tests or inline diagnostics in the file; validation is primarily by successful kernel build, device-tree probe, and runtime peripheral bring-up.
- The explicit use of `qcom_cc_register_rcg_dfs()` is a signal that runtime testing should include QUP/I2C/SPI/UART serial-engine paths, not just probe success.
- No build or runtime tests were executed as part of this research task.
