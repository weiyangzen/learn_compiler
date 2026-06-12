# Research: sources/linux/drivers/clk/mediatek/clk-mt7986-eth.c

## Purpose
This file implements the MT7986 Ethernet and SGMII clock providers. It exports the clocks needed by ETHSYS and two SGMII instances.

## Important APIs and data structures
- `struct mtk_gate_regs sgmii0_cg_regs`, `sgmii1_cg_regs`, and `eth_cg_regs` describe the domain register layouts.
- `struct mtk_gate sgmii0_clks[]`, `sgmii1_clks[]`, and `eth_clks[]` enumerate the actual clocks.
- `struct mtk_clk_desc eth_desc`, `sgmii0_desc`, and `sgmii1_desc` package the descriptors.
- The OF match table binds `mediatek,mt7986-ethsys`, `mediatek,mt7986-sgmiisys_0`, and `mediatek,mt7986-sgmiisys_1`.

## Control flow
This is a generic descriptor-based driver. `mtk_clk_simple_probe()` picks the descriptor from the matched compatible, registers its gates, and publishes the provider. Removal uses `mtk_clk_simple_remove()`.

## Dependencies
The file depends on the MediaTek gate framework, Linux platform-driver support, and the MT7986 clock binding header. Parent names such as `netsys_2x_sel`, `sgm_325m_sel`, `netsys_mcu_sel`, and `top_xtal` must be exported by the root clock tree.

## Integration points
Networking drivers consume the ETHSYS clocks, while SerDes/PHY-facing logic consumes the SGMII clocks. The file bridges the MT7986 root clock graph into network datapath and offload domains, including WOCPU-related clocks.

## Risks
The Ethernet and SGMII descriptors are easy to conflate because the structures are nearly parallel. There is no reset-controller support in this file, so any future consumer expecting reset integration here would be incorrect. Network offload clocks such as `eth_wocpu*` are especially sensitive to parent mismatches.

## Test and build signals
Signals include successful probe of all three compatibles and correct downstream resolution of ETH and SGMII clock names. Network datapath and SGMII link bring-up provide the strongest runtime checks.
