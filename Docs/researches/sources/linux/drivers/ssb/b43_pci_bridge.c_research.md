# Research: sources/linux/drivers/ssb/b43_pci_bridge.c

## Purpose
This file provides a small PCI bridge registration layer for Broadcom 43xx wireless PCI devices that host an SSB bus. It is built into the SSB object instead of a standalone module.

## Important APIs/Data Structures
`b43_pci_bridge_tbl` lists supported Broadcom and BCM_GVC PCI device IDs. `b43_pci_bridge_driver` is a minimal `struct pci_driver` containing only a name and ID table. Public init/exit functions are `b43_pci_ssb_bridge_init()` and `b43_pci_ssb_bridge_exit()`.

## Control Flow
At SSB module initialization, `b43_pci_ssb_bridge_init()` calls `ssb_pcihost_register()` with the bridge driver. On teardown, `b43_pci_ssb_bridge_exit()` unregisters it through `ssb_pcihost_unregister()`. Actual probe behavior is supplied by the PCI-host wrapper, not by this file.

## Dependencies
The file depends on PCI core IDs, the SSB public API, and SSB private PCI-host registration helpers. It is compiled only when `CONFIG_SSB_B43_PCI_BRIDGE` is selected.

## Integration Points
It integrates Broadcom 43xx PCI IDs with the generic SSB PCI host path so wireless drivers can discover SSB cores behind these PCI devices. `main.c` invokes the init and exit functions as part of SSB startup and shutdown.

## Risks
The supported device table is static; missing IDs prevent SSB discovery for affected PCI devices. Because the `pci_driver` is minimal, any change in PCI-host wrapper expectations must remain compatible with this thin registration object.

## Test/Build Signals
Build with `CONFIG_SSB_PCIHOST` and `CONFIG_SSB_B43_PCI_BRIDGE`. Runtime validation is PCI modalias matching for listed Broadcom 43xx devices, successful SSB PCI-host registration, and clean unregister during SSB module unload.
