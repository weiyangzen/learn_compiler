# Research: sources/linux/drivers/pci/controller/pcie-mediatek-gen3.c

## Purpose
This file implements the MediaTek Gen3 PCIe host controller driver for MT8192, MT8196, and Airoha EN7581 style controllers. It handles RC mode setup, link training, outbound translation tables, INTx/MSI interrupt domains, PCI power-control device sequencing, SoC-specific reset/clock/PHY power-up, and noirq suspend/resume.

## Important APIs/Data Structures
`struct mtk_gen3_pcie` is the main controller state: MMIO base and physical base, MAC and PHY resets, PHY, bulk clocks, max link speed, lane count, IRQ state, INTx and MSI domains, eight MSI sets, MSI bitmap, and SoC data. `struct mtk_gen3_pcie_pdata` supplies the SoC power-up callback, PHY reset IDs, optional system-clock-ready timing, and flags such as `SKIP_PCIE_RSTB`. `struct mtk_msi_set` records each MSI set's register base, endpoint-visible message address, and saved enable state.

Important APIs include `mtk_pcie_ops` for config-space access, `mtk_pcie_set_trans_table()` for ATR windows, `mtk_pcie_init_irq_domains()` for INTx/MSI parent domains, and `pci_pwrctrl_create_devices()`/`pci_pwrctrl_power_on_devices()` for downstream power control.

## Control Flow
Probe allocates a host bridge, stores SoC match data, sets up IRQ domains and the chained controller IRQ, creates PCI power-control devices, runs controller setup, assigns host ops/sysdata, and calls `pci_host_probe()`. Setup maps the `pcie-mac` resource, obtains resets, PHY, clocks, and optional `num-lanes`, deasserts shared PHY reset accounting, powers the controller via the SoC callback, optionally applies DT `max-link-speed`, then calls `mtk_pcie_startup_port()`.

Startup sets RC mode, link speed/lane capability, optional system-clock-ready time, class code, interrupt masks, DVFSRC voltage request disable, MSI capture registers, ATR translation tables for IO/MEM bridge windows, powers downstream devices, and polls link-up. On link failure it logs the LTSSM state and powers devices down. The interrupt handler dispatches INTx bits to the INTx domain and each pending MSI set to the MSI domain. Suspend requests L2, powers down devices, saves IRQ enable state, and powers down the controller; resume powers back up, restarts the port, and restores IRQ state.

## Dependencies
The driver depends on OF/platform resources, PCI host bridge APIs, PCI power-control helpers, PHY, reset, bulk clocks, runtime PM, irqdomain/MSI library, chained IRQs, syscon/regmap for EN7581 PBus setup, and shared PCI controller timing constants from `../pci.h`.

## Integration Points
The OF match table selects MT8192, MT8196, or EN7581 behavior. DT properties include `pcie-mac` resource name, optional `num-lanes`, optional `max-link-speed`, reset names from SoC data, PHY name `pcie-phy`, and EN7581 `mediatek,pbus-csr`. The driver creates an INTx domain from a child `interrupt-controller` node and an MSI parent domain on the device fwnode. Host bridge resources are converted into ATR windows used for endpoint MMIO/IO transactions.

## Risks
Translation table capacity is limited to eight entries, so fragmented resources can leave ranges partially unmapped with only a warning. Link setup depends on correct reset ordering; EN7581 intentionally has a distinct path because asserting/releasing PCIe reset signals can cause link failures. MSI allocation supports 256 interrupts across eight sets and uses bitmap regions, so multi-MSI alignment matters. The probe error path contains a `goto` before one `dev_err_probe()` call, leaving that diagnostic unreachable. Suspend fails if the link cannot enter L2.

## Test/Build Signals
Build requires PCI, MSI, OF, PHY, reset, PM, regmap/syscon, and PCI power-control support. Runtime signals include max-link-speed override messages, link-down errors with LTSSM state, failed IRQ domain setup, failed power-control creation, and clock/PHY/reset failures. Tests should cover MSI and INTx delivery, suspend/resume with MSI state restoration, EN7581-specific reset sequencing, DT lane/speed overrides, and large or fragmented bridge resources.
