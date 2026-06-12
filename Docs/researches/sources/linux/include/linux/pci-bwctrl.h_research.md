# Research: sources/linux/include/linux/pci-bwctrl.h

## Purpose
Declares PCIe bandwidth thermal cooling device registration for ports.

## Important APIs/Data Structures
The API consists of `pcie_cooling_device_register(struct pci_dev *port)` and `pcie_cooling_device_unregister(struct thermal_cooling_device *cdev)`. `struct thermal_cooling_device` is forward declared.

## Control Flow
With `CONFIG_PCIE_THERMAL`, calls are implemented by PCIe thermal/bandwidth control code. Otherwise registration returns NULL and unregister is a no-op.

## Dependencies
Includes `linux/pci.h` and references the thermal cooling device framework.

## Integration Points
PCIe port drivers or thermal policy code can register a cooling device that controls link bandwidth as a thermal mitigation mechanism.

## Risks
Callers must handle NULL registration in disabled or failure cases. Bandwidth throttling can affect device performance and must be coordinated with thermal policy.

## Test/Build Signals
Build coverage should include `CONFIG_PCIE_THERMAL` on and off. Runtime signals include cooling device creation, sysfs thermal visibility, and link bandwidth changes under thermal governors.
