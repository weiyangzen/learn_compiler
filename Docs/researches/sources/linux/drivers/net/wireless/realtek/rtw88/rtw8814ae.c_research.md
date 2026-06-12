# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8814ae.c

## Purpose

This file is the PCIe bus binding for Realtek RTL8814AE devices in the rtw88 driver family. It registers a Linux `pci_driver` that matches the RTL8814A PCI device ID and passes the shared `rtw8814a_hw_spec` chip descriptor into the common rtw88 PCI probe path.

## Important APIs/Data Structures

- `rtw_8814ae_id_table` is a `struct pci_device_id` table with Realtek vendor ID and device ID `0x8813`.
- Each matched device carries `.driver_data = (kernel_ulong_t)&rtw8814a_hw_spec`, linking PCI enumeration to the RTL8814A chip definition.
- `rtw_8814ae_driver` supplies `.probe = rtw_pci_probe`, `.remove = rtw_pci_remove`, `.shutdown = rtw_pci_shutdown`, and `.driver.pm = &rtw_pm_ops`.
- `MODULE_DEVICE_TABLE(pci, ...)` exposes the alias metadata needed for module autoloading.
- `module_pci_driver(...)` provides module init/exit registration boilerplate.

## Control Flow

At module load, `module_pci_driver` registers `rtw_8814ae_driver` with the PCI subsystem. When a matching Realtek `0x8813` PCI device appears, the kernel calls `rtw_pci_probe`; that common rtw88 PCI probe reads the `driver_data` pointer and initializes the device with `rtw8814a_hw_spec`. Device removal and shutdown flow back through the shared PCI remove and shutdown helpers, while runtime and system power-management callbacks come from `rtw_pm_ops`.

## Dependencies

The file depends on Linux PCI and module infrastructure plus rtw88 PCI support from `pci.h`. It also depends on `rtw8814a.h` for the `rtw8814a_hw_spec` declaration and on the linked RTL8814A chip/table implementation for the descriptor definition.

## Integration Points

This is a thin integration layer between kernel PCI matching and the generic rtw88 PCI transport. It does not configure MAC, PHY, RF, firmware, or coexistence behavior itself; all chip-specific behavior comes from `rtw8814a_hw_spec` and common PCI callbacks.

## Risks

- The only listed PCI ID is `0x8813`; unlisted subsystem/device variants will not bind unless the ID table is extended elsewhere.
- A wrong `driver_data` pointer would cause the PCI transport to initialize with an incompatible chip descriptor.
- The file relies entirely on common PCI callbacks, so transport regressions in `rtw_pci_probe`, power management, or shutdown affect this module directly.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_RTW88_8814AE`-style PCI support and generated PCI module aliases containing Realtek `0x8813`. Runtime signals include module autoload on matching hardware, successful execution of `rtw_pci_probe`, clean suspend/resume through `rtw_pm_ops`, and clean removal/shutdown without PCI resource leaks.
