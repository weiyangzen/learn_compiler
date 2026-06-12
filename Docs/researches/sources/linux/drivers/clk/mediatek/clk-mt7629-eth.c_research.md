# Research: sources/linux/drivers/clk/mediatek/clk-mt7629-eth.c

## Purpose
This file implements the MT7629 Ethernet/SGMII clock driver. It supports both the main Ethernet system and one or more SGMII instances, with custom probe dispatch and a reset controller for ETHSYS.

## Important APIs and data structures
- `struct mtk_gate_regs eth_cg_regs` and `sgmii_cg_regs` define the gate register blocks.
- `struct mtk_gate eth_clks[]` contains the main Ethernet gates.
- `struct mtk_gate sgmii_clks[2][4]` provides two SGMII gate tables with instance-specific clock names.
- `struct mtk_clk_rst_desc clk_rst_desc` exposes the ETHSYS reset bank.
- `clk_mt7629_ethsys_init()` and `clk_mt7629_sgmiisys_init()` are custom registration helpers.
- `clk_mt7629_eth_probe()` dispatches to one of those helpers based on OF match data.

## Control flow
Probe retrieves a function pointer from OF match data and calls either the ETHSYS init path or the SGMIISYS init path. ETHSYS allocates onecell data, registers the Ethernet gates, publishes the provider, then registers the reset controller. SGMIISYS allocates its own onecell data and registers one of the two SGMII gate arrays using a static incrementing `id` to choose between the two instances before publishing the provider. The whole driver is registered with `builtin_platform_driver()`.

## Dependencies
The file depends on the MediaTek gate and clock helper framework, Linux OF/platform support, and the MT7629 clock binding header. It also depends on parent clocks such as `eth2pll`, `eth_500m`, `ssusb_tx250m`, and other SerDes-related sources defined elsewhere.

## Integration points
ETHSYS consumers get both clocks and reset-controller support from this file. SGMII consumers depend on the static two-instance gate table selection, which ties provider behavior to probe ordering of `mediatek,mt7629-sgmiisys` nodes. The file sits between the networking hardware blocks and the higher-level root clock tree.

## Risks
The static `id` used by `clk_mt7629_sgmiisys_init()` is the main maintenance hazard because it assumes predictable probe ordering and exactly two SGMII instances. That is functional but fragile compared with deriving instance identity from DT data. ETHSYS registers the reset controller after provider publication, so partial integration failures are possible if the reset registration path changes.

## Test and build signals
Useful signals are successful built-in probe for both ETHSYS and SGMIISYS nodes, correct per-instance SGMII clock names (`sgmii_*` versus `sgmii_*1`), and working Ethernet reset-controller registration. Runtime link bring-up on both SGMII ports is the strongest validation of the static instance-selection logic.
