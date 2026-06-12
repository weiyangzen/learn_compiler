# Research: sources/linux/drivers/clk/mediatek/clk-mt7981-eth.c

## Purpose
This file provides the MT7981 Ethernet-related clocks for the main ETHSYS block and two SGMII instances.

## Important APIs and data structures
- `struct mtk_gate_regs sgmii0_cg_regs`, `sgmii1_cg_regs`, and `eth_cg_regs` define the three gate banks.
- `struct mtk_gate sgmii0_clks[]`, `sgmii1_clks[]`, and `eth_clks[]` enumerate SGMII and Ethernet gates.
- `struct mtk_clk_desc eth_desc`, `sgmii0_desc`, and `sgmii1_desc` package the domain-specific descriptors.
- The OF match table binds `mediatek,mt7981-ethsys`, `mediatek,mt7981-sgmiisys_0`, and `mediatek,mt7981-sgmiisys_1`.

## Control flow
The driver uses `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`. The common helper chooses the descriptor from OF match data and registers the corresponding domain clocks before publishing the provider.

## Dependencies
Dependencies are the MediaTek common gate/descriptor framework, Linux platform-driver support, and the MT7981 dt-binding header. Parent names such as `netsys_2x`, `sgm_325m`, `netsys_wed_mcu`, and USB-derived SerDes clocks must already exist.

## Integration points
The file is a bridge between the root MT7981 clock tree and networking hardware. The two SGMII descriptors map distinct compatible strings to distinct gate arrays, so board DT topology determines which clocks appear for which port.

## Risks
Because the SGMII and ETHSYS domains are handled in one file, it is easy to accidentally edit one descriptor while intending another. The clocks are sensitive to SerDes parent naming, which often changes alongside PHY work. There is no reset-controller support in this file, so Ethernet consumers must obtain resets elsewhere if needed.

## Test and build signals
Signals include successful probe on all three compatibles and correct downstream resolution of SGMII and ETH gate names. Ethernet link bring-up and WED offload paths exercise different subsets of the exported clocks.
