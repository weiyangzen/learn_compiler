# Research: sources/linux/drivers/vfio/pci/xe/Kconfig

## Purpose

This Kconfig file defines the Intel Xe-specific VFIO PCI variant option. The option enables a driver that builds on generic VFIO PCI and adds migration uAPI support for Intel Graphics SR-IOV virtual functions supported by the Xe driver.

## Important APIs and Data Structures

- `CONFIG_XE_VFIO_PCI` is a tristate option.
- It depends on `DRM_XE` and `PCI_IOV`.
- It selects `VFIO_PCI_CORE`.

## Control Flow

Kconfig controls whether the Xe VFIO PCI module is built. There is no runtime control flow in this file. When selected, the Makefile builds `xe-vfio-pci.o` from `main.o`.

## Dependencies

The option requires the Xe DRM driver and PCI SR-IOV support, and it pulls in the VFIO PCI core used by the variant driver.

## Integration Points

- `xe/Makefile` consumes `CONFIG_XE_VFIO_PCI`.
- The selected driver is expected to use the VFIO PCI core APIs researched in this group.
- The help text identifies migration uAPI as the differentiating behavior beyond generic VFIO PCI.

## Risks

The option is only meaningful when the underlying Xe driver and hardware support SR-IOV VF migration. Enabling it without matching runtime support should not break generic VFIO PCI, but the variant driver must enforce capability checks.

## Test and Build Signals

Build with `CONFIG_XE_VFIO_PCI=m/y` in a configuration that also enables `DRM_XE` and `PCI_IOV`. Negative build coverage should confirm the option is unavailable without those dependencies.
