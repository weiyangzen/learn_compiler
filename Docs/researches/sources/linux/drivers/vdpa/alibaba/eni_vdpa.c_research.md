# Research: sources/linux/drivers/vdpa/alibaba/eni_vdpa.c

## Purpose
`eni_vdpa.c` is a vDPA bridge for Alibaba ENI devices implemented as legacy virtio-pci network devices. It exposes a `vdpa_device` backed by `virtio_pci_legacy_device` operations, handles MSI-X interrupts, and registers with the PCI driver core.

## Important APIs/data structures
`struct eni_vring` stores per-queue notify MMIO address, callback, IRQ, and MSI-X name. `struct eni_vdpa` embeds `struct vdpa_device`, the legacy virtio PCI device, vring array, config callback, IRQ bookkeeping, queue count, and vector count. The `eni_vdpa_ops` table implements feature negotiation, status, reset, queue address/ready/callback/kick operations, config-space access, and IRQ reporting.

## Control flow
Probe enables the PCI device, allocates the vDPA object, probes the legacy virtio-pci interface, computes queue count from device features and net config, allocates vring state, initializes notify addresses, and registers the vDPA device. Feature negotiation adds `VIRTIO_F_ACCESS_PLATFORM` and `VIRTIO_F_ORDER_PLATFORM` while requiring `VIRTIO_NET_F_MRG_RXBUF` if any features are accepted. Setting `DRIVER_OK` requests MSI-X vectors; clearing it or reset frees them. Queue address setup writes the legacy queue PFN, kicks write to `VIRTIO_PCI_QUEUE_NOTIFY`, and config reads/writes byte-copy from the legacy config offset adjusted for MSI-X vectors.

## Dependencies
The driver depends on PCI, MSI-X, vDPA core, virtio core definitions, legacy virtio PCI helpers, and `virtio_net_config`. Kconfig restricts it to x86 with `PCI_MSI` and selects `VIRTIO_PCI_LIB_LEGACY`.

## Integration points
The PCI ID table matches Red Hat/Qumranet virtio network transitional identifiers with net subsystem ID. vDPA core calls `eni_vdpa_ops`, while legacy virtio-pci helper functions perform the actual device register access. Queue and config callbacks bridge hardware interrupts to vDPA client callbacks.

## Risks
The driver is constrained by legacy virtio-pci limitations: queue size cannot be changed, queue state generally cannot be set or queried, and queue disable is approximated by writing queue address zero. IRQ allocation happens on transition to `DRIVER_OK`; failures are logged but `eni_vdpa_set_status()` does not propagate an error because the vDPA status op is void. Config offset depends on vector count and must match legacy layout.

## Test/build signals
Build signals include successful compilation with legacy virtio-pci helpers. Runtime signals include PCI probe, `vdpa_register_device()` success, queue count matching feature/config data, MSI-X allocation on `DRIVER_OK`, valid queue IRQ reporting, legacy config reads, kicks reaching notify IO space, and cleanup through `vdpa_unregister_device()` and `vp_legacy_remove()`.
