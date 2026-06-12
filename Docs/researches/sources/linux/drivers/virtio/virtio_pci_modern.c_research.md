# Research: sources/linux/drivers/virtio/virtio_pci_modern.c

## Purpose
This file adapts modern virtio PCI devices to generic virtio config operations and implements modern-only features such as extended feature arrays, queue reset, shared memory capabilities, SR-IOV admin virtqueue commands, legacy IO admin support plumbing, and device-parts admin operations.

## Important APIs and Data Structures
The file uses `struct virtio_pci_device`, `struct virtio_pci_modern_device`, `struct virtio_pci_admin_vq`, `struct virtio_admin_cmd`, and scatterlists. Important entry points include `virtio_pci_modern_probe()`, `virtio_pci_modern_remove()`, `vp_modern_admin_cmd_exec()`, `vp_modern_avq_done()`, `virtio_pci_admin_has_dev_parts()`, `virtio_pci_admin_mode_set()`, `virtio_pci_admin_obj_create()`, `virtio_pci_admin_obj_destroy()`, metadata/get/set device-parts helpers, and the modern `virtio_config_ops` tables.

## Control Flow
Probe calls the low-level modern probe, chooses config ops with or without device-specific config space, installs queue/config callbacks, records the ISR and virtio ID, and initializes the admin queue lock. Feature finalization accepts ring transport features, exposes SR-IOV/ring reset/admin queue transport features, requires `VIRTIO_F_VERSION_1`, validates common config size against negotiated features, and writes the selected feature array. Queue setup verifies the index, creates a vring, writes queue size and addresses, maps the notify area, and later activates all queues after common `vp_find_vqs()` succeeds. Setting `DRIVER_OK` activates admin queue discovery, command list negotiation, capability discovery, and device-parts object limits.

## Dependencies
The file depends on low-level modern PCI helper exports, common virtio PCI queue/interrupt helpers, virtio ring APIs, PCI capability scanning for shared memory, SR-IOV PF/VF relationships, admin command definitions, scatterlists, completions, spinlocks, IDA allocation, and optional notification hardening.

## Integration Points
The common PCI layer calls `virtio_pci_modern_probe()` first for modern-capable devices. Generic virtio drivers interact through the installed config ops, including `disable_vq_and_reset` and `enable_vq_after_reset` when `VIRTIO_F_RING_RESET` is available. Other VF management code uses the exported admin helpers after obtaining support through PF admin queue negotiation. Shared-memory capability lookup feeds the generic virtio `get_shm_region` hook.

## Risks
Admin command submission is synchronous and protected by a spinlock around virtqueue operations; broken queues or unsupported opcodes return errors that callers must propagate. Queue reset handling temporarily removes queues from interrupt lists and must reinsert them consistently. `vp_get()`/`vp_set()` enforce device config bounds with `BUG_ON()`. Admin queue support depends on common-config length, negotiated feature bits, and command-list negotiation. Device-parts ID allocation must free IDs on command failure and destroy.

## Test and Build Signals
Build coverage requires modern virtio PCI definitions and admin command headers. Runtime signals include modern devices requiring `VIRTIO_F_VERSION_1`, successful extended feature negotiation, queue notify mapping, queue reset disable/enable cycles, shared-memory region discovery, admin queue command-list/capability initialization after `DRIVER_OK`, correct SR-IOV/device-parts helper behavior, and clean fallback when a device lacks device-specific config space.
