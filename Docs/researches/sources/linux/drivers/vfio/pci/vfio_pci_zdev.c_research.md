# Research: sources/linux/drivers/vfio/pci/vfio_pci_zdev.c

## Purpose

This file adds s390 zPCI-specific VFIO PCI support. It contributes zPCI capability records to `VFIO_DEVICE_GET_INFO` and registers or unregisters a zPCI device with KVM when a VFIO device is opened with an associated KVM.

## Important APIs and Data Structures

- `vfio_pci_info_zdev_add_caps()` adds zPCI base, group, utility-string, and path-information capabilities.
- `vfio_pci_zdev_open_device()` registers the zPCI function with KVM through `zpci_kvm_hook.kvm_register`.
- `vfio_pci_zdev_close_device()` unregisters through `zpci_kvm_hook.kvm_unregister`.
- zPCI data comes from `struct zpci_dev`, including DMA bounds, function identifiers, function group fields, MSI metadata, utility string, and PFIP data.

## Control Flow

Info-cap generation first converts the PCI device to a zPCI device with `to_zpci()`. It always attempts to add base and group capabilities, conditionally adds the utility string if available, and then adds PFIP data. Each helper creates the matching VFIO zPCI capability header and calls `vfio_info_add_capability()`.

Open-device handling is no-op when no KVM is attached. When a KVM is present, it calls the registered architecture hook if available or returns `-ENOENT`. Close-device handling mirrors that behavior and skips work if the zPCI device or KVM pointer is absent.

## Dependencies

The file is architecture-specific and depends on s390 zPCI headers, `linux/vfio_zdev.h`, KVM host hooks, CLP constants, and VFIO info-cap helpers. It is compiled behind `CONFIG_VFIO_PCI_ZDEV_KVM`, with stubs in `vfio_pci_priv.h` otherwise.

## Integration Points

- `vfio_pci_ioctl_get_info()` calls `vfio_pci_info_zdev_add_caps()` and ignores `-ENODEV` for non-zPCI devices.
- `vfio_pci_core_enable()` calls `vfio_pci_zdev_open_device()`.
- `vfio_pci_core_disable()` calls `vfio_pci_zdev_close_device()`.
- Userspace receives these fields as VFIO device info capabilities, not as separate regions.

## Risks

Capability contents mirror architecture structures and must remain ABI-compatible with userspace. Open must fail cleanly if KVM registration is expected but the hook is absent. Non-zPCI devices must return `-ENODEV` so generic VFIO PCI remains portable. Optional strings require correct dynamic capability sizing.

## Test and Build Signals

Build on s390 with `CONFIG_VFIO_PCI_ZDEV_KVM`. Runtime signals include zPCI capability chains in `VFIO_DEVICE_GET_INFO`, successful KVM registration on open when a KVM is attached, clean unregister on close, and `-ENODEV` behavior for non-zPCI devices.
