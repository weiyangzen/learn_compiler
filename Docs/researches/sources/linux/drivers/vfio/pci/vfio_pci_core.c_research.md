# Research: sources/linux/drivers/vfio/pci/vfio_pci_core.c

## Purpose

This is the central VFIO PCI core implementation. It owns device enable/disable, region and IRQ ioctls, mmap setup, reset coordination, runtime power management, VGA and SR-IOV handling, VF tokens, eventfd replacement, and module initialization for shared config-space permission data.

## Important APIs and Data Structures

- `vfio_pci_core_enable()` and `vfio_pci_core_disable()` manage PCI enablement, reset attempts, BAR iomaps, config emulation, IRQ cleanup, and power state.
- `vfio_pci_core_register_device()` and `vfio_pci_core_unregister_device()` integrate a `vfio_pci_core_device` with VFIO core and PCI runtime PM.
- `vfio_pci_core_ioctl()` dispatches VFIO PCI ioctls for device info, IRQ info, reset, hot reset, ioeventfd, and IRQ setup.
- `vfio_pci_core_ioctl_feature()` dispatches low-power, VF token, and dmabuf device features.
- `vfio_pci_ioctl_get_region_info()` reports standard BAR/config/ROM/VGA regions and device-specific regions.
- `vfio_pci_core_read()`, `vfio_pci_core_write()`, and `vfio_pci_core_mmap()` route userspace access.
- `struct vfio_pci_vf_token` protects SR-IOV PF/VF collaboration through UUID tokens.
- `vfio_pci_sriov_pfs` tracks PFs for which this driver enabled SR-IOV.
- `memory_lock` protects MMIO availability, mmap faults, power transitions, reset, and dmabuf movement.

## Control Flow

Device registration validates the PCI header type, migration/logging ops, and SR-IOV state, assigns a VFIO device set based on reset topology, initializes SR-IOV token/notifier support, registers VGA arbitration when needed, probes PM behavior, enables runtime PM, and registers the VFIO group device.

Open calls `vfio_pci_core_enable()` through the parent variant driver. Enable resumes runtime PM, clears bus mastering, enables the PCI device, tries a function reset, saves state, configures INTx masking capability, opens zPCI hooks, initializes virtual config space, discovers MSI-X metadata, detects VGA support, and eagerly maps BAR resources. Finish-enable then probes mmap support and increments PF token usage for VFs.

Close tears down dmabufs, disables the device, clears error/request eventfds, and decrements VF token users. Disable exits low-power mode, resets power to D0, clears bus mastering, disables IRQs and ioeventfds, releases device-specific regions and config emulation, unmaps BARs, releases dummy resources, closes zPCI hooks, restores saved state, optionally resets, disables the PCI device, and tries a dev-set reset if needed.

Userspace ioctls copy and validate uAPI headers, then call helpers for region info, IRQ info, IRQ setup, function reset, hot reset discovery, hot reset execution, or ioeventfd registration. Read/write dispatch uses the VFIO region index to call config, BAR, ROM, VGA, or device-specific region handlers. Mmap validates BAR eligibility and installs PFN fault handlers that consult `memory_lock`.

Hot reset walks the affected slot or bus, verifies all affected devices are represented and owned by the caller, obtains runtime PM references, zaps BAR mappings, revokes dmabufs, moves devices to D0, and calls `pci_reset_bus()`.

## Dependencies

This file depends on PCI core, VFIO core, iommufd, runtime PM, eventfd, VGA arbitration, aperture removal, notifier chains, p2pdma setup, and optional EEH support. It calls the subset-local config, interrupt, BAR I/O, dmabuf, IGD, and zPCI helpers declared in `vfio_pci_priv.h`.

## Integration Points

- Variant drivers such as `virtio/main.c` call core init/register/open/close/read/write/mmap/ioctl helpers through `vfio_device_ops`.
- `vfio_pci_config.c` uses the memory-lock and power helpers exported here.
- `vfio_pci_intrs.c` is reached through `VFIO_DEVICE_SET_IRQS`.
- `vfio_pci_rdwr.c` handles region I/O and ioeventfds requested here.
- `vfio_pci_dmabuf.c` is called through the `VFIO_DEVICE_FEATURE_DMA_BUF` feature and during reset/power transitions.
- `vfio_pci_zdev.c` contributes info caps and KVM registration hooks.

## Risks

The major risks are ordering and ownership bugs. Reset paths must coordinate multiple devices without deadlock while preventing mmap and dmabuf access. Runtime PM entry temporarily lets the PCI core suspend the device, so all user access paths must resume and later put the device. Eventfd replacement uses RCU and must preserve references until in-flight users finish. SR-IOV VF token handling must reject untrusted PF/VF combinations without blocking legitimate PF-managed VF creation. Region indexes from userspace are nospec-sanitized in some paths and must remain bounded everywhere.

## Test and Build Signals

Build with `CONFIG_VFIO_PCI_CORE`, plus optional `CONFIG_VFIO_PCI_VGA`, `CONFIG_VFIO_PCI_DMABUF`, `CONFIG_VFIO_PCI_ZDEV_KVM`, `CONFIG_EEH`, and iommufd coverage. Runtime signals include successful bind/unbind of a normal PCI function, region and IRQ info ioctls, BAR mmap fault behavior before and after memory-disable writes, function reset and hot reset ioctls, runtime low-power feature entry/exit, SR-IOV PF/VF token enforcement, and clean close with no leaked eventfds or BAR resources.
