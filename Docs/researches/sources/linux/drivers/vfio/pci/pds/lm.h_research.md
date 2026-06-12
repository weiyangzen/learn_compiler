# Research: sources/linux/drivers/vfio/pci/pds/lm.h

## Purpose
This header defines the PDS live-migration file object and declares migration file lifecycle/state-step helpers.

## Important APIs/Data Structures
- `struct pds_vfio_lm_file` holds the anon-inode file, lock, valid and allocated sizes, page backing memory, scatterlist, DMA SGL, sequential offset cache, and disabled state.
- `pds_vfio_step_device_state_locked()` executes one VFIO migration state transition while the caller holds the device migration mutex.
- `pds_vfio_put_save_file()` and `pds_vfio_put_restore_file()` release active migration files.

## Control Flow
The state-step helper is called repeatedly by `vfio_dev.c` until the requested VFIO migration state is reached. Save and restore put helpers are called on normal state arcs, close, reset, and error cleanup.

## Dependencies
It includes filesystem, mutex, scatterlist, type, and PDS common/admin headers because the migration file object carries both Linux file backing and PDS DMA SGL metadata.

## Integration Points
`vfio_dev.h` embeds save/restore file pointers in `struct pds_vfio_pci_device`. `cmds.c` consumes the scatterlist and SGL fields when issuing save/restore commands.

## Risks
The structure is shared across file operations and firmware command paths. The `disabled` flag and iterator fields must be accessed under the file lock to avoid use-after-disable or stale sequential read state.

## Test/Build Signals
Compile success confirms all PDS migration users share the same file layout. Runtime validation is successful migration file creation, read/write, DMA mapping, release, and cleanup on reset/close.
