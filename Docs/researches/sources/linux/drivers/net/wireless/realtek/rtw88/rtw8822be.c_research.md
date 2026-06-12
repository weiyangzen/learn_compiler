# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822be.c

## Purpose
This file is the PCIe module wrapper for Realtek RTL8822BE devices in the `rtw88` driver family. It binds the PCI device ID `10ec:b822` to the common RTL8822B hardware specification and delegates all device lifecycle work to the shared PCI transport helpers.

## Important APIs/Data Structures
- `rtw_8822be_id_table` is a `struct pci_device_id` array with one Realtek PCI ID entry and a terminating empty entry.
- `.driver_data = (kernel_ulong_t)&rtw8822b_hw_spec` passes the chip-specific `struct rtw_chip_info` to the common probe path.
- `rtw_8822be_driver` is the `struct pci_driver` registered for this module.
- `module_pci_driver(rtw_8822be_driver)` expands to module init/exit registration code.
- Module metadata declares the PCI device table, author, description, and dual BSD/GPL license.

## Control Flow
When the kernel matches a PCI device against `rtw_8822be_id_table`, it calls `rtw_pci_probe`. The common PCI probe retrieves `driver_data`, uses the RTL8822B hardware spec to initialize the `rtw88` core, and then manages MAC/PHY/firmware setup outside this file. Removal, shutdown, power management, and PCI error recovery are routed directly to `rtw_pci_remove`, `rtw_pm_ops`, `rtw_pci_shutdown`, and `rtw_pci_err_handler`.

## Dependencies
This file depends on Linux PCI and module infrastructure plus local `pci.h` and `rtw8822b.h`. It assumes `rtw8822b_hw_spec` is exported or otherwise link-visible and that the shared PCI helper functions provide the full transport implementation.

## Integration Points
The file is the PCI-facing entry point for RTL8822BE. Its only chip integration point is `rtw8822b_hw_spec`; its only transport integration points are the common `rtw88` PCI callbacks. The module name comes from `KBUILD_MODNAME`, so build-system naming controls the visible driver name.

## Risks
The wrapper has little internal logic, but incorrect `driver_data` would bind the device to the wrong chip tables and callbacks. Missing `.err_handler`, `.shutdown`, or `.driver.pm` wiring would affect suspend/resume, shutdown, or PCI error recovery even if basic probe still worked. Adding new PCI IDs in the wrong wrapper would cause mis-probe across related Realtek chips.

## Test/Build Signals
Build signals include successful compilation of the PCI module and a generated `MODULE_DEVICE_TABLE(pci, ...)` alias for `10ec:b822`. Runtime signals include module autoload on matching hardware, successful `rtw_pci_probe`, clean suspend/resume through `rtw_pm_ops`, and clean removal/shutdown paths.
