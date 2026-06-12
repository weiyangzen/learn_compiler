# Research: sources/linux/drivers/vfio/pci/pds/lm.c

## Purpose
This file implements the PDS VFIO live-migration file layer and migration state-step actions. It creates anon-inode save/restore files, backs them with pages and scatterlists, supports userspace read/write, and calls firmware commands at VFIO migration arcs.

## Important APIs/Data Structures
- `struct pds_vfio_lm_file` stores file pointer, lock, valid/allocated size, backing memory/pages, scatterlist, DMA SGL fields, sequential read iterator state, and disabled flag.
- Save file ops expose `.read`; restore file ops expose `.write`; both share release cleanup.
- `pds_vfio_step_device_state_locked()` is the main VFIO migration transition executor.

## Control Flow
Save setup queries firmware for migration state size, allocates an anon-inode file plus backing pages and scatterlist, stores it in `pds_vfio->save_file`, calls `pds_vfio_get_lm_state_cmd()`, and returns the file to userspace. Restore setup creates a fixed-size write-only file; on transition from `RESUMING` to `STOP`, firmware restore is issued and the file is released. P2P/RUNNING arcs call suspend/resume commands and host VF migration status helpers. File read/write paths stream sequentially through the scatterlist-backed pages and reject positioned I/O.

## Dependencies
The file uses anon-inode, stream-open, page mapping, `copy_to_user()`/`copy_from_user()`, scatterlist creation from pages, VFIO migration states, and PDS command helpers.

## Integration Points
`vfio_dev.c` calls `pds_vfio_step_device_state_locked()` while holding `state_mutex`. `cmds.c` later DMA maps the file scatterlist to transfer state to/from firmware. Dirty tracking is disabled when leaving stop-copy.

## Risks
File lifetime uses an extra `get_file()` to keep the backing object alive after returning it to userspace. Release and driver-side disable both modify file state, so locking must remain intact. Restore write grows `size` with writes and depends on the fixed allocation being large enough for `union pds_lm_dev_state`.

## Test/Build Signals
Runtime signals include valid nonzero state-size query, successful save file read, restore file write followed by firmware load, correct P2P suspend/resume arcs, and clean file disablement on close/reset.
