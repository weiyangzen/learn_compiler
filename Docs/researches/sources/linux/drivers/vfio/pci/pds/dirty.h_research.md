# Research: sources/linux/drivers/vfio/pci/pds/dirty.h

## Purpose
This header defines PDS dirty-tracking state and declares the VFIO log-operation implementation.

## Important APIs/Data Structures
- `struct pds_vfio_region` stores host seq/ack bitmaps, bitmap byte length, IOVA start/size/page size, device SGL metadata, and device bitmap offset.
- `struct pds_vfio_dirty` stores the active region array, region count, and enabled flag.
- Public helpers read and update enabled state, disable tracking, and implement VFIO log start/stop/report.

## Control Flow
The header has no direct runtime flow. It documents the state that `dirty.c` allocates at log start, updates during report/read-and-clear, and frees at log stop or reset.

## Dependencies
It relies on PDS SGL element types from PDS admin headers included by implementation files, VFIO `struct vfio_device`, `struct iova_bitmap`, and interval-tree range roots passed to log-start.

## Integration Points
`struct pds_vfio_pci_device` embeds `struct pds_vfio_dirty` through `vfio_dev.h`, and `vfio_dev.c` installs the declared start/stop/report functions as `vfio_log_ops`.

## Risks
The enabled flag is a simple boolean and depends on callers holding the migration state mutex for synchronization. Region metadata must remain consistent with firmware tracking setup until disabled.

## Test/Build Signals
Compile success verifies the dirty state embeds cleanly in the main PDS VFIO device. Runtime signals are successful VFIO logging start/report/stop and reset cleanup without stale enabled state.
