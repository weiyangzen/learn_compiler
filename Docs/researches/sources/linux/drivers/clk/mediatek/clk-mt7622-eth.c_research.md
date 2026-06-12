# Research: sources/linux/drivers/clk/mediatek/clk-mt7622-eth.c

## Purpose
This file provides the MT7622 Ethernet-related clocks for both the main Ethernet system and the SGMII subsystem, including a reset controller for the Ethernet block.

## Important APIs and data structures
- `struct mtk_gate_regs eth_cg_regs` and `sgmii_cg_regs` describe the two gate banks.
- `struct mtk_gate eth_clks[]` and `sgmii_clks[]` define the main Ethernet and SGMII gate sets.
- `u16 rst_ofs[]` and `struct mtk_clk_rst_desc clk_rst_desc` describe the simple reset bank for ETHSYS.
- `struct mtk_clk_desc eth_desc` includes both clocks and reset descriptor; `sgmii_desc` is clocks only.
- OF matches bind `mediatek,mt7622-ethsys` and `mediatek,mt7622-sgmiisys`.

## Control flow
The driver uses the generic `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()` paths. Depending on compatible, the helper registers either the ETH descriptor with reset support or the SGMII descriptor without resets, then publishes the provider.

## Dependencies
The implementation depends on the MediaTek clock descriptor framework, Linux platform-driver support, and the MT7622 clock binding header. Ethernet gates depend on parent names such as `eth2pll`, `txclk_src_pre`, and `eth_500m`, while SGMII gates depend on USB/SerDes-related parents.

## Integration points
The driver bridges root clocks into networking subsystems. The ETHSYS node additionally exposes reset-controller functionality to Ethernet consumers. The SGMII side links the networking path to PHY/SerDes clocks produced elsewhere in the MT7622 clock tree.

## Risks
ETH and SGMII are described in one file but with different descriptor capabilities, so a future edit can easily add reset behavior to the wrong domain or omit it where needed. Because the parent names cross from networking into USB/SerDes-like sources, integration errors may appear far from this file.

## Test and build signals
Key signals are successful simple-probe registration for both compatibles, successful reset-controller behavior on ETHSYS, and proper resolution of gate names by Ethernet MAC and SGMII consumers. Link bring-up over SGMII is an especially useful runtime check.
