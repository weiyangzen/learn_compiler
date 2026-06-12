# Research: sources/linux/drivers/clk/mediatek/clk-mt7629-hif.c

## Purpose
This file exports the MT7629 HIF clocks for PCIe and SuperSpeed USB subsystems. It is a descriptor-based leaf provider with reset support.

## Important APIs and data structures
- `struct mtk_gate_regs pcie_cg_regs` and `ssusb_cg_regs` define the two gate blocks.
- `struct mtk_gate ssusb_clks[]` and `pcie_clks[]` provide the USB and PCIe gate sets.
- `struct mtk_clk_rst_desc clk_rst_desc` models the shared simple reset bank.
- `struct mtk_clk_desc ssusb_desc` and `pcie_desc` package clocks plus reset support.
- The file matches `mediatek,mt7629-pciesys` and `mediatek,mt7629-ssusbsys`.

## Control flow
The platform driver uses the generic simple-probe path. Depending on compatible, `mtk_clk_simple_probe()` registers either the PCIe descriptor or the SSUSB descriptor and exposes the provider and reset controller. Removal is handled by `mtk_clk_simple_remove()`.

## Dependencies
Dependencies include the common MediaTek clock descriptor framework, Linux platform-driver support, and the MT7629 clock binding header. Parent names such as `from_top_ahb`, `from_top_axi`, `pcie0_mac_en`, and `to_usb3_ref` connect this file to root clocks and PHY clocks defined elsewhere.

## Integration points
PCIe and USB controllers are direct consumers. The file also exposes reset-controller functionality to those domains. Its parent contracts make it dependent on the MT7629 root clock driver and on PHY-related providers.

## Risks
The module description still says "MT2701 HIF clocks driver", which is metadata drift that can mislead debugging and maintenance. Functionally the file is simple, but it combines multiple subsystems with different parent contracts, so partial breakage is possible if only one domain’s parents are renamed.

## Test and build signals
Signals include successful probe on both compatibles, correct reset-controller behavior, and downstream PCIe/USB consumers acquiring their clocks without unresolved-parent warnings. Enumeration and USB3 bring-up provide practical runtime evidence.
