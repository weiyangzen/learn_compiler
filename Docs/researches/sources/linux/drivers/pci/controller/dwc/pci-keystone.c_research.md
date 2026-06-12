# Research: sources/linux/drivers/pci/controller/dwc/pci-keystone.c

## Purpose
This file is the Texas Instruments Keystone/AM654 DesignWare PCIe glue driver. It supports root-complex mode for legacy Keystone and AM654, and endpoint mode for AM654. Its main job is to bind TI application registers, PHY/reset/mode controls, local interrupt routing, and AM654 endpoint quirks to the generic DesignWare host and endpoint cores.

## Important APIs/Data Structures
`struct keystone_pcie` is the driver-private state: it holds the embedded `struct dw_pcie *`, application register resource, PHY/device-link arrays, INTx/MSI IRQ domains, device ID, viewport count, lane count, and `is_am6` capability flag. `struct ks_pcie_of_data` selects RC/EP mode, host or EP ops, and DWC core version from compatible data.

Important ops tables are `ks_pcie_host_ops`, `ks_pcie_am654_host_ops`, `ks_pcie_dw_pcie_ops`, and `ks_pcie_am654_ep_ops`. The driver exports behavior into the generic core through DesignWare callbacks for link start/stop/status, DBI2 writes, host init/MSI init, and endpoint IRQ/features.

## Control Flow
`ks_pcie_probe()` matches compatible data, maps `app` and `dbics`, sets `pci->dbi_base`, requests the shared error IRQ, reads lane/viewport properties, obtains optional lane PHYs, enables PHYs, enables runtime PM, programs RC/EP mode through syscon, then dispatches to either `dw_pcie_host_init()` or `dw_pcie_ep_init()` plus `dw_pcie_ep_init_registers()`.

In RC mode, `ks_pcie_host_init()` installs root and child config-space ops, configures INTx/MSI chained interrupts, stops link training, programs application outbound windows, writes IO range type, and patches vendor/device ID from `ti,syscon-pcie-id`. `ks_pcie_msi_host_init()` configures BAR0 as the MSI target and calls `dw_pcie_allocate_domains()`. In EP mode, AM654 initializes BAR0 DBI2 masking, advertises a custom BAR layout, and raises INTx/MSI/MSI-X through local app registers or generic EP helpers.

## Dependencies
The driver depends on Linux PCI, MSI, IRQ domain, chained IRQ, PHY, GPIO, runtime PM, syscon/regmap, platform resources, and `pcie-designware.h`. It is gated by `CONFIG_PCI_KEYSTONE_HOST`, `CONFIG_PCI_KEYSTONE_EP`, `CONFIG_PCI_MSI`, and `CONFIG_ARM` for the external-abort hook path.

## Integration Points
It integrates with the generic DWC core through `dw_pcie_host_init()`, `dw_pcie_ep_init()`, `dw_pcie_ep_init_registers()`, `dw_pcie_allocate_domains()`, `dw_pcie_own_conf_map_bus()`, generic EP MSI/MSI-X helpers, and DWC DBI accessors. It also registers a global PCI fixup, `ks_pcie_quirk()`, to cap downstream MRRS to 256 bytes on Keystone RCs and 128 bytes on AM654 PG1.0.

## Risks
Config-space accesses on link-down platforms can trigger bus errors; the driver mitigates with link checks and, on ARM, a fault hook that converts absent-device config aborts into all-ones reads. IRQ setup is platform-specific and can silently disable MSI/INTx on AM6 when child interrupt-controller nodes are absent. The endpoint BAR feature table intentionally leaves reserved BAR behavior unchanged, with comments warning that future BAR semantics need care. PHY cleanup uses lane-count loops and device links, so partial-probe failures are sensitive to loop index correctness.

## Test/Build Signals
Build coverage should include RC and EP configs, `CONFIG_PCI_MSI=y/n`, and ARM fault-hook builds. Runtime signals include error IRQ messages, MSI vector delivery through the Keystone app registers, INTx domain dispatch, MRRS fixup logs, link-up status via `PCIE_PORT_DEBUG0`, and successful endpoint `pci_epc_init_notify()`. The source in this snapshot also shows suspicious duplicated/comment text in places; a compiler build is the strongest signal for this file.
