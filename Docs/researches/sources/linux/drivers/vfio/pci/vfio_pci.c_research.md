# Research: sources/linux/drivers/vfio/pci/vfio_pci.c

## Purpose
This file is the generic `vfio-pci` meta-driver. It binds PCI devices through driver override or dynamic IDs, delegates most device behavior to VFIO PCI core, applies module policy knobs, and registers/unregisters the PCI driver.

## Important APIs/Data Structures
- Module parameters include `ids`, `nointxmask`, optional `disable_vga`, `disable_idle_d3`, `enable_sriov`, and `disable_denylist`.
- `vfio_pci_ops` is the generic `vfio_device_ops` table, including VFIO core read/write/mmap/ioctl/IOMMUFD hooks and PASID attach/detach.
- `vfio_pci_dev_ops` exposes `get_dmabuf_phys` through VFIO PCI core.
- `vfio_pci_table` matches any PCI device through `PCI_DRIVER_OVERRIDE_DEVICE_VFIO`.

## Control Flow
Module init passes policy parameters to VFIO PCI core, registers the PCI driver, parses the `ids` module parameter, and adds dynamic IDs. Probe rejects denylisted devices unless disabled, allocates a `vfio_pci_core_device`, stores drvdata, assigns PCI ops, and registers with VFIO PCI core. Open enables the core device, optionally initializes Intel IGD regions, and finishes enable. Remove unregisters and drops the VFIO device. SR-IOV configuration is forwarded only if `enable_sriov` is set.

## Dependencies
The file depends on VFIO PCI private/core helpers, Linux PCI driver APIs, module parameters, dynamic ID registration, Intel IGD support when configured, IOMMUFD physical hooks, and VFIO PCI core error handlers.

## Integration Points
It is the default VFIO PCI binding path for devices without a more specific VFIO vendor driver. Vendor drivers in this work item follow the same VFIO core registration pattern but add migration or memory behavior.

## Risks
The denylist blocks devices with known stability/security issues; disabling it is explicitly risky. Dynamic ID parsing must reject malformed IDs without failing module init. SR-IOV enablement can expose VFs that require userspace PF support. Policy parameters are module-global and affect all bound devices.

## Test/Build Signals
Build signals include successful `vfio-pci` module compilation with configured optional VGA/IOV support. Runtime signals include driver registration, dynamic ID log messages, denylist warnings, successful open/close through VFIO PCI core, optional IGD region setup, and SR-IOV configure behavior gated by `enable_sriov`.
