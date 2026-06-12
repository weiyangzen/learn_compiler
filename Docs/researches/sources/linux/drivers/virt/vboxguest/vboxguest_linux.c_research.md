# Research: sources/linux/drivers/virt/vboxguest/vboxguest_linux.c

## Purpose

`vboxguest_linux.c` is the Linux-facing wrapper for the VirtualBox guest driver. It detects the VMMDev PCI device, maps hardware resources, registers misc character devices and an input device, wires interrupts to the core, exposes host attributes in sysfs, and exports a short-lived global device accessor for related modules.

## Important APIs/Data Structures

- PCI identity constants are `VBOX_VENDORID` and `VMMDEV_DEVICEID`.
- `/dev/vboxguest` and `/dev/vboxuser` are backed by `vbg_misc_device_fops` and `vbg_misc_device_user_fops`.
- `vbg_misc_device_requestor()` derives VMMDev requestor flags from current credentials and inode group membership.
- `vbg_pci_probe()` and `vbg_pci_remove()` are the main device lifecycle callbacks.
- `vbg_create_input_device()` registers an absolute pointer device named "VirtualBox mouse integration".
- `vbg_get_gdev()` and `vbg_put_gdev()` export guarded access to the singleton `struct vbg_dev`.

## Control Flow

On probe, the driver allocates `struct vbg_dev`, enables the PCI device, claims I/O and MMIO resources, maps the VMMDev memory region, validates its version and size, fills miscdevice descriptors, initializes the core, creates the input device, requests the IRQ, registers both misc devices, installs the singleton `vbg_gdev`, and stores driver data.

User opens are converted into `vbg_session` objects by calling `vbg_core_open_session()` with requestor flags. Ioctl handling copies and validates a `struct vbg_ioctl_hdr`, allocates either DMA32 VMMDev request memory or ordinary kernel memory, delegates to `vbg_core_ioctl()`, and copies bounded output back to user space. Close delegates to `vbg_core_close_session()`.

Mouse input open sets absolute mouse features in the core; close clears them. Mouse-position events are delivered through `vbg_linux_mouse_event()`, which performs a preallocated mouse status request and reports ABS_X/ABS_Y through the input subsystem.

## Dependencies

This file depends on Linux PCI, miscdevice, input, poll/ioctl, user-copy, credential, module, and resource-management APIs. It depends on `vboxguest_core.h` for the core contract and on `linux/vbox_utils.h` for logging helpers implemented by the utilities file.

## Integration Points

- Binds to the VirtualBox VMMDev PCI device and provides the only hardware discovery path in this subset.
- Bridges user-space ioctls into `vboxguest_core.c`.
- Bridges core mouse events into the Linux input subsystem.
- Exports `vbg_get_gdev()`/`vbg_put_gdev()` for other VirtualBox guest modules such as shared folders.
- Exposes `host_version` and `host_features` via PCI device attributes.

## Risks

- Ioctl buffer sizing is security-sensitive. The handler must reject inconsistent `_IOC_SIZE`, undersized headers, and buffers larger than 16 MiB.
- VMMDev request buffers are allocated below 4G to avoid bounce-buffering; using normal memory for those requests would break host access on some systems.
- Probe error labels must unwind in reverse order without leaving registered misc devices, IRQs, or initialized core state behind.
- `vbg_get_gdev()` intentionally keeps `vbg_gdev_mutex` locked until `vbg_put_gdev()`, so callers must be short-lived and balanced.

## Test/Build Signals

Build signals include successful PCI driver compilation with `vboxguest_core.c` and utility symbols. Runtime signals include PCI probe success, sysfs `host_version` and `host_features` readability, misc device open/ioctl/close, input device registration, IRQ delivery, mouse coordinate reporting, and clean remove/unload paths.
