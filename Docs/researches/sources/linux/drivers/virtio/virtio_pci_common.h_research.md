# Research: sources/linux/drivers/virtio/virtio_pci_common.h

## Purpose
This header defines the shared data model and cross-file interfaces for the virtio PCI transport. It lets legacy, modern, common PCI, and admin-command code operate on a single `struct virtio_pci_device` while keeping mode-specific register access in separate files.

## Important APIs and Data Structures
`struct virtio_pci_vq_info` stores a virtqueue pointer, list node, and MSI-X vector. `struct virtio_pci_admin_vq` tracks the admin virtqueue, lock, supported command/capability bitmaps, device-parts ID allocator, queue name, and queue index. `struct virtio_pci_device` embeds `struct virtio_device`, the PCI device, a union of legacy and modern device state, ISR pointer, queue lists, queue-info array, MSI-X bookkeeping, and mode callback pointers. The header declares common helpers such as `vp_find_vqs()`, `vp_del_vqs()`, `vp_notify()`, affinity helpers, legacy/modern probe/remove functions, admin queue helpers, and `virtio_pci_vf_get_pf_dev()`.

## Control Flow
The header does not execute control flow itself, but it defines the callback contract used during probe: a mode-specific probe initializes register state, assigns config ops, and fills `setup_vq`, `del_vq`, `config_vector`, and optionally `avq_index`. The common layer then uses those callbacks for interrupt allocation, queue creation, queue deletion, and admin queue detection.

## Dependencies
It includes Linux module, list, PCI, allocation, interrupt, virtio, virtio config, virtio ring, virtio PCI legacy/modern, highmem, spinlock, and mutex headers. It also depends on configuration symbols `CONFIG_VIRTIO_PCI_LEGACY` and `CONFIG_VIRTIO_PCI_ADMIN_LEGACY` for conditional declarations and admin command bitmap composition.

## Integration Points
All selected virtio PCI implementation files include or rely on this header. The admin command bitmaps define which command families can be offered to devices, including legacy IO commands when configured and device-parts commands unconditionally for admin-capable modern devices. `to_vp_device()` is the canonical conversion from generic virtio device to PCI transport state.

## Risks
The callback pointers in `struct virtio_pci_device` must be initialized consistently before the device is registered, or generic queue/config operations will dereference invalid transport hooks. The admin command bitmap is configuration-dependent, so code must not assume legacy admin IO exists on all builds. `admin_vq.name` is sized for `avq.$vq_index`, so unusually formatted names would not fit if this convention changes.

## Test and Build Signals
Build signals include successful compilation across legacy-enabled, legacy-disabled, and admin-legacy configurations. Runtime validation comes indirectly through modern and legacy PCI devices creating queues, config vectors being assigned, admin queue detection via `vp_is_avq()`, and exported helper users resolving PF virtio devices.
