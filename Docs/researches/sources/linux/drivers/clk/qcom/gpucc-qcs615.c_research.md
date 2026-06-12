# Research: sources/linux/drivers/clk/qcom/gpucc-qcs615.c

## Purpose
This file provides the QCS615 GPU clock controller driver. It models two local PLLs, clock roots for GMU and GX graphics, multiple branch clocks, resets, and CX/GX GDSCs, then delegates registration to the generic Qualcomm clock-controller probe path.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are the SoC’s two alpha PLLs; PLL0 uses slew-capable default PLL ops and PLL1 covers a lower-frequency range.
- `gpu_cc_gmu_clk_src` and `gpu_cc_gx_gfx3d_clk_src` are central `struct clk_rcg2` roots for control and graphics clocks.
- `gpu_cc_qcs615_clocks`, `gpu_cc_qcs615_hws`, `gpu_cc_qcs615_resets`, `gpu_cc_qcs615_gdscs`, and `gpu_cc_qcs615_desc` capture the exported resources.
- `clk_qcs615_regs_crc_configure()` is wired through `qcom_cc_driver_data.clk_regs_configure` to apply SoC-specific register programming around CRC behavior and GMU wake/sleep settings.
- `gpu_cc_qcs615_driver_data` also lists the alpha PLLs and a critical CBCR entry.

## Control flow
The file declares the PLLs, parent maps, frequency tables, RCG roots, branch clocks, GDSCs, reset map, and registration descriptor. Unlike drivers with custom local probes, `gpu_cc_qcs615_probe()` directly calls `qcom_cc_probe()`. The interesting setup is pushed into descriptor metadata: the common probe can see `gpu_cc_qcs615_driver_data`, configure both PLLs, preserve the listed critical CBCR, and call `clk_qcs615_regs_crc_configure()`. That hook updates the GMU branch wake/sleep fields and enables the clock ramp controller path by writing `0x1028` and `0x1024` registers after reset.

## Dependencies
- Qualcomm clock framework helpers, including alpha PLL, branch, RCG, divider, mux, and regmap clock support.
- Generic Qualcomm CC layer from `common.h`.
- GDSC and reset support.
- Device-tree bindings from `dt-bindings/clock/qcom,qcs615-gpucc.h`.

## Integration points
- Device tree must advertise `qcom,qcs615-gpucc` and provide the parent clocks in the expected order.
- Consumers use the QCS615 dt-binding IDs for branches such as `GPU_CC_GX_GFX3D_CLK`, `GPU_CC_CX_GMU_CLK`, and the two PLL exports.
- The descriptor exports both `clks` and `clk_hws`, so some internal hardware-only clocks are expected to participate without full `clk_regmap` wrappers.
- Power integration occurs through the CX and GX GDSCs, and reset integration through the listed BCR offsets.

## Risks
- The driver relies on common-probe callback ordering; if `clk_regs_configure` runs at the wrong time relative to PLL setup or registration, CRC behavior could be unstable.
- The CRC enabling writes are magic constants with no local validation path.
- A mismatch between `gpu_cc_qcs615_hws` and external consumers could break internal divider exposure without obvious compile-time errors.
- Because local probe does not check anything beyond `qcom_cc_probe()`, debugging hardware-specific failures requires understanding the common framework internals.

## Test/build signals
- Build signal: platform driver metadata is conventional and uses `MODULE_LICENSE("GPL")`.
- Runtime signal: successful probe depends on the common QCOM CC path calling `clk_qcs615_regs_crc_configure()` and registering both GDSCs plus all clocks and resets.
- The explicit comment about CRC bypass after POR indicates hardware bring-up is sensitive to post-reset register programming rather than mere resource registration.
