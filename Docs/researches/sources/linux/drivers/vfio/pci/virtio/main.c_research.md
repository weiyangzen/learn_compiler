# Research: sources/linux/drivers/vfio/pci/virtio/main.c

## Purpose

This file registers the virtio VFIO PCI variant driver. It selects the correct `vfio_device_ops` for generic VFIO PCI behavior, migration-capable virtio VFs, or transitional legacy I/O plus migration, and wires the variant into PCI probe/remove and AER reset notifications.

## Important APIs and Data Structures

- `virtiovf_pci_probe()` allocates `struct virtiovf_pci_core_device`, selects ops, enables migration capability when supported, and registers the VFIO PCI core device.
- `virtiovf_pci_open_device()` wraps core enable with optional legacy I/O open and migration open.
- `virtiovf_pci_close_device()` closes migration then delegates to core close.
- `virtiovf_pci_init_device()` initializes core state plus legacy I/O when transitional legacy support is selected.
- `virtiovf_vfio_pci_ops`, `virtiovf_vfio_pci_lm_ops`, and `virtiovf_vfio_pci_tran_lm_ops` are the operation tables.
- `virtiovf_pci_table[]` binds only Red Hat/Qumranet virtio-net and virtio-block override IDs `0x1041` and `0x1042`.

## Control Flow

Probe defaults to generic virtio VFIO PCI ops. For virtual functions, it optionally detects legacy I/O support and switches to transitional legacy/migration ops, then checks virtio admin device-parts support for live migration and switches to migration ops when legacy I/O is not active. It allocates the VFIO device, initializes migration capability if needed, stores core-device drvdata, and calls `vfio_pci_core_register_device()`.

Open enables the generic VFIO PCI core, opens legacy I/O if compiled and selected, opens migration state, and then calls `vfio_pci_core_finish_enable()`. Close disables migration resources and calls the core close path. Remove unregisters the core device and releases the VFIO device reference.

AER reset-done notifications reset legacy cached state and notify the migration layer; error-detected notifications reuse the generic VFIO PCI AER error handler.

## Dependencies

The file depends on VFIO PCI core APIs, virtio PCI admin feature probes, optional legacy I/O helpers, migration helpers from `migrate.c`, PCI driver infrastructure, and iommufd physical bind/attach ops.

## Integration Points

- The operation tables delegate most behavior to `vfio_pci_core_*` helpers.
- Migration ops are installed by `virtiovf_set_migratable()` in `migrate.c`.
- Legacy ops route region info and read/write through `legacy_io.c`.
- `vfio_pci_core_register_device()` enforces generic VFIO PCI constraints and runtime PM setup.
- PCI AER reset hooks bridge hardware reset events into legacy and migration cleanup.

## Risks

Ops selection combines compile-time legacy support with runtime virtio admin support. Wrong selection could expose legacy overlays to unsupported devices or omit migration on capable devices. Open error handling must undo core enable if legacy open fails. The migration-aware close path is different from generic close only for migration-capable ops, so operation tables must stay consistent with resource ownership.

## Test and Build Signals

Build with `CONFIG_VIRTIO_VFIO_PCI` and with legacy support both enabled and disabled. Runtime signals include successful binding through driver override for virtio-net and virtio-block VF IDs, migration flags present only when device-parts admin support exists, transitional ops selected only for supported legacy virtio-net VFs, clean probe failure unwinding, and AER reset-done cleanup.
