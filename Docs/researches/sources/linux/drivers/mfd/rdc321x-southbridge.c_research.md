# Research: sources/linux/drivers/mfd/rdc321x-southbridge.c

## Purpose

This file is the MFD wrapper for the RDC321x southbridge PCI device. It enables the PCI function and registers watchdog and GPIO platform children with fixed I/O resources and platform data.

## Important APIs/Data Structures

- `rdc321x_wdt_resource[]` describes the watchdog control I/O range.
- `rdc321x_gpio_resources[]` describes two GPIO control I/O ranges.
- `rdc321x_wdt_pdata` and `rdc321x_gpio_pdata` are static platform-data blocks populated with the parent PCI device pointer during probe.
- `rdc321x_sb_cells[]` contains two MFD cells: `rdc321x-wdt` and `rdc321x-gpio`.
- `rdc321x_sb_table[]` matches the RDC R6030 PCI device.

## Control Flow

- `rdc321x_sb_probe()` enables the PCI device with `pci_enable_device()`.
- Probe stores the PCI device pointer into both watchdog and GPIO platform-data structs.
- It calls `devm_mfd_add_devices()` to register both fixed children and passes no parent resource or IRQ domain.
- Driver registration is handled by `module_pci_driver()`.

## Dependencies

- Depends on PCI, platform-device children, MFD core, and RDC321x register/resource definitions from `<linux/mfd/rdc321x.h>`.
- Child watchdog and GPIO drivers must understand the static resource names and platform-data structs.
- The hardware is discovered through PCI vendor/device IDs rather than DT.

## Integration Points

- The watchdog child receives `wdt-reg` I/O resources and a platform-data pointer containing the southbridge PCI device.
- The GPIO child receives `gpio-reg1` and `gpio-reg2` I/O resources plus maximum GPIO count and parent PCI pointer.
- devm-managed MFD registration ties child lifetime to the PCI device.

## Risks

- Static platform-data globals mean only one active southbridge instance is represented correctly.
- There is no explicit PCI disable in this file; devm removes children, but PCI enable state depends on PCI core/module teardown behavior.
- Resource windows are fixed constants, so any hardware variant with different layout would need new data.
- Probe does not request PCI regions before child registration; child drivers must coordinate actual I/O access safely.

## Test/Build Signals

- Build signal: compile with PCI and MFD support plus RDC321x header definitions.
- Probe signal: PCI enable failure should log and abort; success should create `rdc321x-wdt` and `rdc321x-gpio` platform devices.
- Runtime signal: child drivers should be able to access their named I/O resources and parent PCI pointer.
- Enumeration signal: matching requires `PCI_VENDOR_ID_RDC` and `PCI_DEVICE_ID_RDC_R6030`.
