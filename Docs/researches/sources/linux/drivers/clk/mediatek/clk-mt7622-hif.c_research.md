# Research: sources/linux/drivers/clk/mediatek/clk-mt7622-hif.c

## Purpose
This file exports the MT7622 high-speed interface clocks for PCIe/SATA and SuperSpeed USB domains. It also attaches a simple reset controller to both descriptors.

## Important APIs and data structures
- `struct mtk_gate_regs pcie_cg_regs` and `ssusb_cg_regs` define the two gate banks.
- `struct mtk_gate ssusb_clks[]` and `pcie_clks[]` enumerate USB and PCIe/SATA gate outputs.
- `u16 rst_ofs[]` and `struct mtk_clk_rst_desc clk_rst_desc` model the shared reset bank.
- `struct mtk_clk_desc ssusb_desc` and `pcie_desc` pair the clock arrays with reset support.
- The file matches `mediatek,mt7622-pciesys` and `mediatek,mt7622-ssusbsys`.

## Control flow
The driver delegates probe and remove to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`. Based on the matched compatible, the common helper registers either the PCIe/SATA descriptor or the SSUSB descriptor and exposes the provider/reset controller.

## Dependencies
Dependencies are the MediaTek common gate/descriptor framework, Linux platform-driver support, and the MT7622 clock binding header. Parent names such as `axi_sel`, `hif_sel`, `pcie0_mac_en`, `sata_asic`, and `to_usb3_ref` tie this file to the root clock tree and PHY-specific providers.

## Integration points
This provider is consumed by PCIe, SATA, and USB controller drivers. The same file also serves as the reset-controller bridge for those subsystems. Because HIF blocks depend on both transport clocks and PHY/reference clocks, the file integrates several independently provided parent domains.

## Risks
The mixed PCIe/SATA and USB scope makes the file broader than a single-function leaf driver. Mislabeling a parent can break only a subset of ports or only one sideband clock, producing partial hardware failure that is harder to diagnose. Reset behavior is shared structurally even though the descriptors represent different subsystems.

## Test and build signals
Signals include successful probe for both compatibles, working reset-controller registration, and downstream consumers resolving all required port-specific clocks. PCIe enumeration, SATA detection, and USB3 bring-up provide practical runtime validation.
