# Research: sources/linux/drivers/vfio/pci/virtio/common.h

## Purpose

This header defines shared virtio VFIO PCI state for the driver, migration file protocol, data buffers, and optional legacy I/O overlay. It is the internal contract among `main.c`, `migrate.c`, and `legacy_io.c`.

## Important APIs and Data Structures

- `enum virtiovf_migf_state` tracks migration file state: error, precopy, or complete.
- `enum virtiovf_load_state` tracks resume-stream parsing state.
- `struct virtiovf_data_buffer` wraps scatter-gather pages used for save/resume data.
- `struct virtiovf_migration_header` is the stream record header containing record size, flags, and tag.
- `struct virtiovf_migration_file` stores anon-inode file state, locks, buffer lists, object id, stream position, and owning virtio VFIO device.
- `struct virtiovf_pci_core_device` embeds `struct vfio_pci_core_device` and adds optional legacy I/O fields plus migration state.
- Prototypes expose migration lifecycle, reset notification, and conditional legacy I/O hooks.

## Control Flow

The header has no executable flow, but it defines the states used by `migrate.c`. Save files move through precopy or complete states while buffers are queued for reads. Resume files parse a header, optional unknown records, device-data chunks, and admin-command submission. Device migration state is stored in `virtiovf_pci_core_device::mig_state` and protected by `state_mutex`.

## Dependencies

It depends on kernel base types, virtio IDs/layout headers, `linux/vfio_pci_core.h`, and `linux/virtio_pci.h`. Legacy I/O fields are present only under `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY`.

## Integration Points

- `main.c` allocates `struct virtiovf_pci_core_device`, selects ops, and calls migration/legacy hooks.
- `migrate.c` implements the migration prototypes and consumes the migration structures.
- `legacy_io.c` implements the legacy I/O prototypes and uses legacy-only fields.
- The embedded `core_device` makes the variant compatible with generic VFIO PCI core helpers.

## Risks

This header encodes stream ABI details for migration files. Changes to record tags, flags, or structure interpretation must be compatible with userspace migration streams. Lock ownership is split among `state_mutex`, migration file `lock`, `list_lock`, `reset_lock`, and optional `bar_mutex`, so field usage must remain consistent with implementation locking.

## Test and Build Signals

Build both with and without `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY` to verify conditional fields and prototypes. Runtime migration tests should exercise save, precopy, stop-copy, resume, reset-during-migration, and close paths.
