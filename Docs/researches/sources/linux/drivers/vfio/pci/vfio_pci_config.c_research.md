# Research: sources/linux/drivers/vfio/pci/vfio_pci_config.c

## Purpose

This file implements VFIO PCI configuration-space virtualization. It lets userspace read and write PCI config registers while masking, virtualizing, or trapping fields that cannot safely be handed directly to a guest, such as BARs, capability next pointers, interrupt disable, MSI enable state, power-management controls, and function-level reset bits.

## Important APIs and Data Structures

- `struct perm_bits` describes per-capability virtualization masks, write masks, and optional read/write callbacks.
- `cap_perms[]` and `ecap_perms[]` are shared permission tables for standard and extended PCI capabilities.
- `vdev->vconfig` stores the virtual config-space image exposed to userspace.
- `vdev->pci_config_map` maps each config byte to a capability id or one of the private access markers `PCI_CAP_ID_INVALID` and `PCI_CAP_ID_INVALID_VIRT`.
- `vfio_pci_init_perm_bits()` and `vfio_pci_uninit_perm_bits()` allocate and release shared permission masks used by all VFIO PCI devices.
- `vfio_config_init()` and `vfio_config_free()` allocate per-device virtual config storage, discover capabilities, and tear down MSI-specific permissions.
- `vfio_pci_config_rw()` and `vfio_pci_config_rw_single()` are the exported config-space access paths.
- `vfio_pci_core_range_intersect_range()` is a small exported helper used by virtio VFIO code to patch subranges of config reads and writes.

## Control Flow

Initialization begins with shared permission setup. Basic header permissions virtualize BARs, capability pointers, interrupt pin/line fields, and the INTx disable bit. Capability-specific setup adds callbacks for PM, VPD, PCI-X, PCIe, AF, AER, and power-budgeting extended capabilities.

`vfio_config_init()` allocates the byte map and virtual config image, reads the standard header, saves real BAR values for reset recovery, applies VF and `no_command_memory` fixups, hides unusable INTx, then walks standard and extended capability chains. Hidden capabilities are removed from the virtual chain by rewriting next pointers. Supported capabilities have their bytes copied into `vconfig` and their map entries filled.

Runtime config access enters through `vfio_pci_config_rw()`, masks the VFIO region offset, and repeatedly calls `vfio_pci_config_rw_single()`. The single-access helper trims each access to one aligned 1/2/4-byte chunk inside one capability, chooses the proper `perm_bits`, copies data from or to userspace, and dispatches the capability read/write callback.

Special write callbacks implement side effects: command writes lock and zap memory mappings when memory decode is disabled, PM writes call `vfio_pci_set_power_state()`, VPD writes proxy through `pci_read_vpd()`/`pci_write_vpd()`, PCIe and AF FLR bits trigger `pci_try_reset_function()`, and MSI writes clamp queue size and keep MSI enable controlled by VFIO IRQ ioctls.

## Dependencies

The file depends on PCI config helpers, VFIO uAPI definitions, userspace copy helpers, and private VFIO PCI hooks from `vfio_pci_priv.h`. It calls into core memory-lock helpers, dmabuf revocation, INTx mask/unmask, and power-state management. It also relies on PCI capability layout constants from the kernel PCI headers.

## Integration Points

- `vfio_pci_core_enable()` calls `vfio_config_init()` after enabling the PCI function.
- `vfio_pci_core_disable()` calls `vfio_config_free()` during device close.
- `vfio_pci_core_init()` initializes shared permission bits at module load.
- `vfio_pci_core_read()` and `vfio_pci_core_write()` route config-region accesses here.
- `virtio/legacy_io.c` uses `vfio_pci_core_range_intersect_range()` to overlay transitional virtio config values.

## Risks

Config-space emulation is security-sensitive because wrong write masks can expose host-owned control registers. BAR and memory-enable handling must keep `memory_lock`, mmap zapping, and dmabuf revocation ordered or userspace can access a device while decode is disabled or reset is in progress. Capability walking must avoid loops, overlaps, and incorrect next-pointer rewriting. MSI state is split between config-space emulation and IRQ ioctls, so mismatches can leave hardware enabled contrary to the virtual view.

## Test and Build Signals

Useful build coverage is `CONFIG_VFIO_PCI_CORE`, with `CONFIG_VFIO_PCI_INTX`, `CONFIG_VFIO_PCI_DMABUF`, and architecture extended-config support enabled where possible. Runtime signals include successful `VFIO_DEVICE_GET_REGION_INFO` for config space, correct guest-visible capability chains, BAR sizing reads, VPD access, PM state transitions, FLR through PCIe or AF capability writes, and MSI/MSI-X enablement exclusively through VFIO IRQ ioctls.
