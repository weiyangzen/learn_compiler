# Research: sources/linux/drivers/clk/mediatek/clk-mt7988-eth.c

## Purpose
This file implements the MT7988 Ethernet clock providers for ETHDMA, two SGMII instances, and ETHWARP, with reset-controller support on the ETHWARP domain.

## Important APIs and data structures
- `struct mtk_gate_regs ethdma_cg_regs`, `sgmii_cg_regs`, and `ethwarp_cg_regs` describe the three register layouts.
- `struct mtk_gate ethdma_clks[]`, `sgmii0_clks[]`, `sgmii1_clks[]`, and `ethwarp_clks[]` enumerate the clocks in each domain.
- `u16 ethwarp_rst_ofs[]`, `u16 ethwarp_idx_map[]`, and `struct mtk_clk_rst_desc ethwarp_rst_desc` define the sparse reset-controller mapping for ETHWARP.
- `struct mtk_clk_desc ethdma_desc`, `sgmii0_desc`, `sgmii1_desc`, and `ethwarp_desc` package the domain descriptors.
- OF matching covers `mediatek,mt7988-ethsys`, `mediatek,mt7988-sgmiisys0`, `mediatek,mt7988-sgmiisys1`, and `mediatek,mt7988-ethwarp`.

## Control flow
The file is fully descriptor-based. `mtk_clk_simple_probe()` selects the descriptor from the OF match data, registers the gate array, and publishes the provider. For ETHWARP the same path also registers the reset-controller data embedded in `ethwarp_desc`. Removal uses `mtk_clk_simple_remove()`.

## Dependencies
Dependencies include the MediaTek gate and reset descriptor framework, Linux OF/platform support, and the MT7988 clock/reset binding headers. Parent names such as `netsys_2x_sel`, `netsys_gsw_sel`, `netsys_mcu_sel`, and `eip197_sel` must come from upstream providers.

## Integration points
This file bridges the root MT7988 clock graph into high-speed Ethernet datapath blocks. ETHDMA and ETHWARP clocks are consumed by different networking engines, while SGMII domains tie into PHY/SerDes port logic. The ETHWARP reset controller is a direct integration point for reset consumers inside that domain.

## Risks
The file mixes four related but different hardware blocks in one translation unit, increasing the chance of descriptor-level cross-contamination. ETHWARP reset mapping is sparse and explicit, so dt-binding drift would break reset consumers without necessarily breaking clock registration. The use of inverse no-setclr gate ops also makes correct register semantics important.

## Test and build signals
Signals include successful probe on all four compatibles, correct registration of the ETHWARP reset controller, and downstream resolution of ETHDMA, SGMII, and ETHWARP clocks. High-speed network bring-up across multiple port types is the most meaningful runtime check.
