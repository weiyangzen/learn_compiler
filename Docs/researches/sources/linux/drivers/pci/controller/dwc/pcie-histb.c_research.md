# Research: sources/linux/drivers/pci/controller/dwc/pcie-histb.c

## Purpose
This file implements the HiSilicon STB DesignWare PCIe host controller driver. It handles STB-specific control registers, DBI read/write sideband enable bits, clocks, resets, optional external regulator and PHY, endpoint reset GPIO, Root Port mode selection, and link-state detection.

## Important APIs/data structures
`struct histb_pcie` stores a pointer to `struct dw_pcie`, four clocks, optional PHY/regulator/reset GPIO, three reset controls, and the control MMIO base. Key callbacks are `histb_pcie_read_dbi()`, `histb_pcie_write_dbi()`, `histb_pcie_link_up()`, `histb_pcie_start_link()`, and `histb_pcie_host_init()`. A custom `pci_ops` restricts own-config access to slot 0.

## Control flow
Probe allocates controller and DWC state, maps `control` and `rc-dbi`, obtains optional regulator and reset GPIO, fetches clocks/resets and optional PHY, initializes the PHY when present, then enables host resources. Host enable powers the regulator, asserts endpoint reset, enables clocks in bus/sys/pipe/aux order, and pulses resets. DWC host init then calls host init, which installs custom bridge ops and sets RC work mode.

DBI reads and writes temporarily enable sideband DBI access in STB control registers. Link start sets APP LTSSM enable. Link-up requires XMLH and RDLH link-up bits plus LTSSM active state. Remove disables host resources and exits the PHY.

## Dependencies
The driver depends on DWC host APIs, Linux clocks, reset controls, regulators, GPIO descriptors, optional PHY, platform MMIO resources, and PCI bridge operations.

## Integration points
It matches `hisilicon,hi3798cv200-pcie`, registers as a module platform driver, and integrates via `dw_pcie_ops` and `dw_pcie_host_ops`. It replaces the host bridge's own config-space ops with `histb_pci_ops`.

## Risks
Sideband DBI access must be toggled exactly around each access. Optional PHY handling assumes firmware may have already initialized hardware when no PHY is described. Host init only sets RC mode; most power sequencing happens before DWC core init.

## Test/build signals
Build signals include `module_platform_driver(histb_pcie_platform_driver)` and OF module table. Runtime signals include clocks/resets available, optional regulator enable, DWC host initialization, link-up bits reaching active state, and successful config access through the custom root-bus operations.
