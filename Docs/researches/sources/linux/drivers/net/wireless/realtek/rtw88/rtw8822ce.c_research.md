# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822ce.c

## Purpose
This file is the PCI glue module for RTL8822CE devices. It binds PCI device IDs to the shared RTL8822C hardware specification and delegates lifecycle handling to the common rtw88 PCI layer.

## Important APIs/Data Structures
- `rtw_8822ce_id_table` matches Realtek PCI IDs `0xC822` and `0xC82F`.
- `driver_data = &rtw8822c_hw_spec` passes the chip descriptor to the common probe path.
- `rtw_8822ce_driver` is a `struct pci_driver` wired to `rtw_pci_probe`, `rtw_pci_remove`, `rtw_pci_shutdown`, `rtw_pm_ops`, and `rtw_pci_err_handler`.
- `MODULE_DEVICE_TABLE(pci, ...)` exposes modalias data for autoload.

## Control Flow
Kernel PCI matching selects an ID table entry, then `module_pci_driver()` registers `rtw_8822ce_driver`. Probe flows directly into `rtw_pci_probe`, which consumes `rtw8822c_hw_spec`; removal, shutdown, power management, and PCI error recovery are all handled by common PCI callbacks.

## Dependencies
The file depends on Linux PCI/module APIs, `pci.h` for rtw88 PCI operations and PM/error handlers, and `rtw8822c.h` for the chip hardware spec.

## Integration Points
It integrates the RTL8822C chip code with PCI enumeration, module autoload, system suspend/resume, shutdown, and PCI error recovery. It does not implement hardware programming itself.

## Risks
The main risks are incomplete PCI ID coverage or incorrect `driver_data`, which would prevent devices from probing or cause the wrong chip descriptor to be used. Since all logic is delegated, callback contract changes in the common PCI layer must keep this initializer in sync.

## Test/Build Signals
Build signal is successful compilation when `CONFIG_RTW88_8822CE` or equivalent module selection is enabled. Runtime signals are module autoload for the two PCI IDs, successful `rtw_pci_probe`, suspend/resume through `rtw_pm_ops`, and clean removal/shutdown.
