# Research: sources/linux/include/linux/pci-pwrctrl.h

## Purpose
Declares a framework for powering resources required before certain PCI devices can be detected, using platform devices and device links.

## Important APIs/Data Structures
`struct pci_pwrctrl` contains the controlling device, `power_on` and `power_off` callbacks, and private notifier, device-link, and workqueue fields. APIs initialize the context, mark/unmark a device ready, register devm-managed readiness, and create/destroy/power on/off power-control devices for a parent.

## Control Flow
A platform power-control device initializes `pci_pwrctrl`, powers resources, marks the PCI device ready to trigger bus rescan and device-link setup, then unsets readiness when tearing down. Parent-level helpers are implemented only when `CONFIG_PCI_PWRCTRL` is enabled; otherwise they return success or no-op.

## Dependencies
Includes notifier and workqueue headers and forward declares `struct device` and `struct device_link`.

## Integration Points
OF-described platform devices that control regulators, GPIOs, or clocks for PCI endpoints use this API to coordinate pre-enumeration power and later PCI device power-management hierarchy.

## Risks
Power callbacks must be ordered relative to PCI rescans. Device links must reflect the controlling parent to avoid suspend/resume or reset ordering bugs. Disabled stubs mean parent code may compile without actually creating power-control children.

## Test/Build Signals
Build coverage should toggle `CONFIG_PCI_PWRCTRL`. Runtime signals include platform power device creation, successful PCI rescan after readiness, device-link presence, and correct power-off on teardown.
