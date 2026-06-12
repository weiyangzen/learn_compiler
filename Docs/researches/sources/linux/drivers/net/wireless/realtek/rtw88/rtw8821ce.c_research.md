# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8821ce.c

## Purpose

`rtw8821ce.c` is the PCI bus binding module for RTL8821CE devices. It identifies supported PCI device IDs, associates them with the shared RTL8821C hardware specification, and delegates probe/remove/power-management/shutdown/error handling to the common rtw88 PCI core.

## Important APIs/data structures

- `rtw_8821ce_id_table[]`: `struct pci_device_id` table matching Realtek PCI IDs `0xB821` and `0xC821`, with `.driver_data` set to `&rtw8821c_hw_spec`.
- `MODULE_DEVICE_TABLE(pci, rtw_8821ce_id_table)`: exports modalias information for automatic module loading.
- `rtw_8821ce_driver`: `struct pci_driver` using `KBUILD_MODNAME`, the ID table, `rtw_pci_probe`, `rtw_pci_remove`, `rtw_pm_ops`, `rtw_pci_shutdown`, and `rtw_pci_err_handler`.
- `module_pci_driver(rtw_8821ce_driver)`: generates module init/exit registration.

## Control flow

When the PCI core finds a matching device, it calls `rtw_pci_probe`. The ID table's `driver_data` provides the shared `rtw8821c_hw_spec`, so the common rtw88 PCI path can allocate and initialize the correct chip. Removal, shutdown, suspend/resume, and PCI error recovery flow through the common callbacks named in `rtw_8821ce_driver`.

## Dependencies

The file includes Linux module and PCI headers plus local `pci.h` and `rtw8821c.h`. It depends on the shared RTL8821C chip descriptor and the common PCI transport implementation from the rtw88 driver.

## Integration points

This module is the PCI-facing entry point for RTL8821C. It links the kernel PCI device model to the rtw88 core and chip-specific data. The device table also integrates with userspace module autoloading through generated PCI modaliases.

## Risks

- Missing or incorrect device IDs prevent hardware from binding to the driver.
- Wrong `driver_data` would initialize a matching PCI device with the wrong chip specification.
- Common PCI callbacks are assumed to handle all device-specific behavior through `rtw8821c_hw_spec`; this file has no local fallback logic.

## Test/build signals

Build should produce the `rtw8821ce` module with no unresolved references to `rtw8821c_hw_spec` or rtw88 PCI callbacks. Runtime signals include correct modalias loading for IDs `10ec:b821` and `10ec:c821`, successful `rtw_pci_probe`, suspend/resume through `rtw_pm_ops`, and clean removal/shutdown.
