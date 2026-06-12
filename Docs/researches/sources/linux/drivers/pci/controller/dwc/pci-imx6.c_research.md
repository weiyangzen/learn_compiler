# Research: sources/linux/drivers/pci/controller/dwc/pci-imx6.c

## Purpose
This file is the NXP/Freescale i.MX DesignWare PCIe wrapper for many i.MX6, i.MX7, i.MX8, and i.MX95 variants in host and endpoint modes. It handles variant-specific GPR/SerDes programming, PHY and clock control, reset and PERST# sequencing, link speed workarounds, endpoint features, MSI/LUT state, suspend/resume, and PCI fixups.

## Important APIs and Data Structures
`enum imx_pcie_variants` enumerates supported SoCs and EP variants. `struct imx_pcie_drvdata` is the variant table: mode, flags, DBI length, GPR compatible, LTSSM/mode bit locations, endpoint features, and callbacks for PHY init, refclk, reset, PLL wait, and CLKREQ cleanup. `struct imx_pcie` stores DWC pointer, reset GPIO, clocks, regulators, PHY, GPR regmap, resets, power domains, i.MX95 LUT state, MSI control save slot, and mutex. DWC host ops and endpoint ops wire the wrapper into DesignWare core.

## Control Flow
Probe allocates `dw_pcie` and wrapper state, selects drvdata from OF match, installs host ops, optionally maps an i.MX7 PHY workaround region, gets reset GPIO, clocks, PHY driver, resets, GPR or SerDes regmap, TX tuning properties, link speed, regulators, power domains, and platform driver data. Endpoint variants call `imx_add_pcie_ep()`, which reuses host-style hardware init, sets endpoint ops/features, initializes endpoint core/registers, notifies EPC, and for i.MX95 adds a default LUT entry. Host variants set DWC flags, initialize host core, and enable MSI capability if MSI is active.

## Dependencies
The file depends on DWC host/endpoint core, syscon/regmap, i.MX GPR headers, PHY framework, reset framework, clocks, regulators, PM domains, GPIO, OF address parsing, PCI endpoint framework, and ARM abort hooks when built for ARM.

## Integration Points
Host mode integrates through `dw_pcie_host_init()` and optional bridge `enable_device`/`disable_device` callbacks for i.MX95 LUT stream-ID programming. Endpoint mode integrates through `dw_pcie_ep_init()` and endpoint feature tables. The driver registers through `device_initcall()` so ARM external abort handling can be installed before deferred probe. A PCI fixup limits root-port config size for variants with short DBI space.

## Risks
Variant flags drive nearly every branch; incorrect drvdata can break clocks, resets, mode selection, suspend, MSI, or endpoint BAR layout. The Gen1-first speed workaround intentionally returns success even after link recovery failure, after resetting PHY and logging debug registers. i.MX95 LUT mapping depends on consistent `iommu-map`/`msi-map` stream IDs and only 6-bit SID hardware. Suspend/resume must preserve MSI and LUT state for variants that power down controller context.

## Test and Build Signals
Built by `CONFIG_PCI_IMX6` selected from host or endpoint Kconfig. High-value tests are per-compatible probe, RC enumeration, EP function bind, PERST#/reset timing, PHY PLL lock, CLKREQ override cleanup, Gen1-to-higher-speed retrain, i.MX95 LUT add/remove with IOMMU/MSI maps, MSI save/restore across suspend, and ARM abort/fixup behavior on older i.MX6 systems.
