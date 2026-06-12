# Research: sources/linux/fs/orangefs/orangefs-bufmap.h

## Purpose
This header declares the OrangeFS shared-buffer map interface. It lets device, file, inode, and directory code initialize mapped buffers, allocate slots, release slots, and copy data to or from the mapped descriptors.

## Important APIs and Data Structures
The declared APIs are `orangefs_bufmap_size_query()`, `orangefs_bufmap_initialize()`, `orangefs_bufmap_finalize()`, `orangefs_bufmap_run_down()`, `orangefs_bufmap_get()`, `orangefs_bufmap_put()`, `orangefs_readdir_index_get()`, `orangefs_readdir_index_put()`, `orangefs_bufmap_copy_from_iovec()`, and `orangefs_bufmap_copy_to_iovec()`. It references `struct ORANGEFS_dev_map_desc` and `struct iov_iter` without defining them.

## Control Flow
The header has no executable flow. It expresses the expected lifecycle: initialize from a daemon map descriptor, query descriptor size, get/put I/O slots or readdir indices around operations, copy data through slots, finalize on daemon shutdown, and run down outstanding references before freeing the map.

## Dependencies
The declarations depend on protocol definitions for `ORANGEFS_dev_map_desc` and Linux iterator types for I/O copying. Implementations are in `orangefs-bufmap.c`.

## Integration Points
`devorangefs-req.c` uses initialization and shutdown APIs. `file.c` and `inode.c` use slot and copy APIs for data I/O. `dir.c` uses readdir index allocation. `orangefs-kernel.h` also references `orangefs_bufmap_put()` for cancel cleanup.

## Risks
Callers must pair every successful get with a put, and must not copy through a slot after daemon shutdown. The header does not encode ownership or locking requirements, so misuse must be prevented by the surrounding request/device lifecycle.

## Test and Build Signals
Build signals are clean prototypes across all OrangeFS objects. Runtime signals come from successful buffer-map ioctl setup, I/O using shared slots, readdir slot use, and clean teardown after daemon exit without stuck waiters or leaked pinned pages.
