# Research: sources/linux/drivers/vfio/pci/virtio/migrate.c

## Purpose

This file implements live migration support for virtio VFIO PCI VFs using virtio PCI admin device-parts commands. It provides VFIO migration ops, save and resume anon-inode files, precopy support, P2P stop/resume mode transitions, stream record headers, scatter-gather data buffers, and reset-driven migration cleanup.

## Important APIs and Data Structures

- `virtiovf_set_migratable()` installs `vfio_migration_ops` and migration flags.
- `virtiovf_open_migration()` and `virtiovf_close_migration()` initialize and tear down migration runtime state.
- `virtiovf_migration_reset_done()` defers or performs cleanup after PCI reset.
- `struct virtiovf_migration_file` stores the save/resume file, locks, buffer queues, object id, current stream position, record metadata, and state.
- `struct virtiovf_data_buffer` stores allocated pages in an `sg_append_table` and caches sequential page lookup.
- `virtiovf_pci_set_device_state()`, `virtiovf_pci_get_device_state()`, and `virtiovf_pci_get_data_size()` implement `vfio_migration_ops`.
- Save file ops are `virtiovf_save_read()` and `virtiovf_precopy_ioctl()`.
- Resume file ops are `virtiovf_resume_write()`.

## Control Flow

Migration capability setup initializes `state_mutex` and `reset_lock`, sets VFIO flags for stop-copy, P2P, and pre-copy, and assigns migration ops. Opening a migratable device starts in `VFIO_DEVICE_STATE_RUNNING`; close disables any active migration files.

State transitions are serialized by `state_mutex` and decomposed through `vfio_mig_get_next_state()`. Running to running-P2P and pre-copy to pre-copy-P2P set virtio stopped mode via `virtio_pci_admin_mode_set()`. The reverse transitions clear stopped mode. Stop to stop-copy creates a save file and captures complete device data. Running to pre-copy creates a save file with initial data and rate-limited future dirty-size refresh. Stop to resuming creates a resume file with initial target buffers and an admin object id. Cancellation or return to stop/running disables active files.

Save flow allocates a virtio resource object id, queries device-parts size, reads device context into SG pages with `virtio_pci_admin_dev_parts_get()`, prefixes each data chunk with `struct virtiovf_migration_header`, and queues buffers to be read by userspace. Precopy ioctl reports remaining initial bytes and dirty bytes, and may read another device context chunk when rate limiting permits and new dirty size exists.

Resume flow parses a stream of migration headers. Device-data records fill a buffer after an embedded virtio resource-object command header, then submit it through `virtio_pci_admin_dev_parts_set()`. Unknown mandatory tags fail with `-EOPNOTSUPP`; optional tags are read and skipped.

Reset handling sets `deferred_reset` under `reset_lock`. If `state_mutex` is available, cleanup happens immediately; otherwise `virtiovf_state_mutex_unlock()` handles the deferred reset before releasing the mutex.

## Dependencies

The file depends on VFIO migration core, anon inode files, virtio PCI admin resource object commands, PCI runtime support, scatterlist page allocation, ratelimit helpers, userspace copy helpers, and the shared structures in `common.h`.

## Integration Points

- `main.c` calls `virtiovf_set_migratable()` during probe when virtio admin device-parts support exists.
- `main.c` calls open/close migration around generic VFIO PCI open/close.
- AER reset-done handling calls `virtiovf_migration_reset_done()`.
- VFIO core invokes the installed `migration_set_state`, `migration_get_state`, and `migration_get_data_size` ops.
- Save/resume file descriptors are returned by migration state transitions and then accessed directly by userspace.

## Risks

This code has several subtle lifetime and locking risks. Migration files hold admin object ids that must be destroyed on cancellation, reset, close, and error. Reset cleanup intentionally avoids ABBA deadlocks with VFIO higher-level locks by deferring work through `state_mutex` unlock. Save and resume streams are position-sensitive and use stream files, so out-of-order or seeked accesses are rejected. SG end marking is temporarily modified before admin calls and must always be restored. Unknown mandatory stream records correctly fail, while optional records must be skipped without corrupting parser state.

## Test and Build Signals

Build with `CONFIG_VIRTIO_VFIO_PCI` and virtio admin device-parts support. Runtime signals include VFIO migration flags reporting stop-copy, P2P, and pre-copy; state transitions through running, pre-copy, P2P, stop, stop-copy, and resuming; readable save fd data with headers; precopy ioctl returning initial and dirty bytes; writable resume fd applying chunks; `migration_get_data_size()` matching admin metadata; cancellation cleanup; and reset during active migration forcing files into error state.
