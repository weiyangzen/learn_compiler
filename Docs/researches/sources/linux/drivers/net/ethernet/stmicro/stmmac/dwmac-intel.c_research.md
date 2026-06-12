# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-intel.c

## Purpose
This file implements Intel PCI DWMAC/STMMAC glue for Quark, Elkhart Lake, Tiger Lake, Alder Lake, Alder Lake-N/Raptor Lake-P style mGBE devices, including SerDes power control, PSE/PCH PTP configuration, cross-timestamp support, MSI setup, DMI PHY addressing, and per-device platform data.

## Important APIs/Data Structures
Important structures are `struct intel_priv_data`, `struct stmmac_pci_info`, `struct stmmac_pci_func_data`, `struct stmmac_pci_dmi_data`, `struct pmc_serdes_regs`, and `struct pmc_serdes_reg_info`. Major callbacks include `intel_serdes_powerup`, `intel_serdes_powerdown`, `tgl_get_interfaces`, `intel_crosststamp`, `intel_mac_finish`, per-device setup functions such as `ehl_sgmii_data`, `ehl_pse*_data`, `tgl_*_data`, `adln_sgmii_phy0_data`, and `quark_default_data`, plus `intel_eth_pci_probe`/`remove`.

## Control Flow
PCI probe allocates Intel private data and STMMAC platform data, allocates MDIO and safety config, enables and maps BAR0, initializes default MSI vector indexes and SerDes address, runs the device-specific setup callback from the PCI ID table, maps resources, configures multi-MSI or falls back to a single IRQ, then calls `stmmac_dvr_probe`.

Quark setup uses DMI to map PCI function to PHY address and configures RMII defaults. mGBE setup configures queue counts, FIFO sizes, DMA/AXI parameters, clock registration, PTP clock frequency programming, VLAN fail queue, XPCS/PCS selection, timestamp snapshot parameters, and MSI vector offsets. SerDes paths program MDIO registers and PMC IPC register tables for 1G/2.5G modes, with power-state polling.

## Dependencies
The file depends on PCI, DMI, fixed-rate clocks, x86 ART CPUID, Intel PMC IPC, MDIO, XPCS/phylink integration through STMMAC, DWMAC4/PTP registers, MSI/MSI-X, and the local `dwmac-intel.h`.

## Integration Points
The PCI ID table binds many Intel device IDs to setup data. The common STMMAC core consumes the filled platform data, SerDes callbacks, cross timestamp callback, MSI resource arrays, and suspend/resume hooks.

## Risks
PMC IPC and MDIO SerDes programming are platform-sensitive and can fail after partial state changes. `intel_tsn_lane_is_available` loops with `<= max_tsn_lane_regs`, which can read one element past the array because the stored value is an `ARRAY_SIZE`. Fixed-rate clock registration must be unwound on probe failures; current failure unwind is concentrated under IRQ/probe errors. Cross timestamping excludes external snapshot mode and relies on interrupt wait timing. Multi-MSI vector math assumes queue counts and base vectors fit below 32.

## Test/Build Signals
Build with `CONFIG_DWMAC_INTEL`. Runtime tests should cover Quark DMI PHY mapping, no-DMI fallback, EHL/TGL/ADL/ADLN PCI IDs, SGMII and RGMII modes, 1G/2.5G SerDes switching, PMC IPC failure injection, ART-present and ART-absent timestamp paths, multi-MSI and single-IRQ fallback, suspend/resume D3/D0 transitions, and fixed-clock cleanup on probe failure.
