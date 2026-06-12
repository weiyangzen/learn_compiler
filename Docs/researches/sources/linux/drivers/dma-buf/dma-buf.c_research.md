# Research: sources/linux/drivers/dma-buf/dma-buf.c

## Purpose
Implements the core DMA-BUF object model: exporting shared buffers as files, importing them from file descriptors, attaching devices, mapping/unmapping for DMA, coordinating CPU access, implicit-fence polling, userspace ioctls, vmap/mmap handling, global iteration, and debugfs reporting.

## Important APIs/data structures
- Global registry: `dmabuf_list`, `dmabuf_list_mutex`, `dma_buf_iter_begin()`, `dma_buf_iter_next()`.
- File lifecycle helpers: `dma_buf_getfile()`, `dma_buf_release()`, `dma_buf_file_release()`.
- Export/import APIs:
  - `dma_buf_export()`
  - `dma_buf_fd()`
  - `dma_buf_get()`
  - `dma_buf_put()`
- Attachment/mapping APIs:
  - `dma_buf_dynamic_attach()`, `dma_buf_attach()`, `dma_buf_detach()`
  - `dma_buf_pin()`, `dma_buf_unpin()`
  - `dma_buf_map_attachment()`, `dma_buf_map_attachment_unlocked()`
  - `dma_buf_unmap_attachment()`, `dma_buf_unmap_attachment_unlocked()`
  - `dma_buf_invalidate_mappings()`
- CPU/user mapping APIs:
  - `dma_buf_begin_cpu_access()`, `dma_buf_end_cpu_access()`
  - `dma_buf_mmap()`
  - `dma_buf_vmap()`, `dma_buf_vmap_unlocked()`
  - `dma_buf_vunmap()`, `dma_buf_vunmap_unlocked()`
- Poll/ioctl helpers:
  - `dma_buf_poll()`
  - `dma_buf_ioctl()`
  - `dma_buf_export_sync_file()` / `dma_buf_import_sync_file()` when sync-file is enabled.
- Debug wrapper: `struct dma_buf_sg_table_wrapper` used under `CONFIG_DMABUF_DEBUG`.

## Control flow
Export begins in `dma_buf_export()`: validate exporter ops, take a module reference, allocate an anon inode-backed file, allocate and initialize the `struct dma_buf`, install a private reservation object when the exporter did not supply one, publish the file backpointer, add the object to the global list, and return it to the exporter.

Import is file-descriptor based: `dma_buf_fd()` installs the file into the caller's fd table, while `dma_buf_get()` validates that a fetched file is a DMA-BUF and returns the `struct dma_buf`.

Device attachment allocates a `struct dma_buf_attachment`, optionally calls the exporter's `attach()` op, then links it into `dmabuf->attachments` under the reservation lock. Detach removes it from the list first, then calls exporter cleanup.

DMA mapping requires the reservation lock. `dma_buf_map_attachment()` optionally pins the buffer for static importers, calls the exporter's `map_dma_buf()`, waits on implicit fences for static attachments, optionally wraps the SG table in debug mode to hide `struct page` access, and returns the mapped SG table. Unmap reverses the wrapper and pinning decisions.

CPU access begins with optional exporter hooks, then waits on the reservation object's implicit fences according to read/write direction. Userspace reaches the same coherence hooks through `DMA_BUF_IOCTL_SYNC`. `dma_buf_mmap()` and the internal file `mmap` path validate bounds then delegate to exporter `mmap()` handlers. Kernel `vmap`/`vunmap` keep a refcounted cached mapping under the reservation lock.

Polling bridges implicit fences to `poll()`/`epoll()`: it registers callbacks on the reservation fences for read or write visibility and wakes waiters when the relevant fence set signals. Optional sync-file ioctls export the current implicit fence set or import external fences back into the reservation object.

Release removes the object from the global list, checks for active vmaps or poll callbacks, calls the exporter release op, destroys an internal reservation object if allocated inline, drops the module reference, and frees memory.

## Dependencies
- Public DMA-BUF, DMA fence, fence-unwrap, sync-file, and reservation-object APIs.
- Kernel file/inode/mount/pseudo-fs infrastructure.
- Debugfs and tracepoints.
- Exporter-provided `struct dma_buf_ops` implementations.

## Integration points
- Central contract between exporters, importers, userspace fds, and implicit synchronization via `struct dma_resv`.
- Consumed by heap exporters in this directory and by external GPU/media/display drivers.
- Integrates with sync-file when `CONFIG_SYNC_FILE` is enabled.
- Exposes debug state through `debugfs/dma_buf/bufinfo`.

## Risks
- Locking rules are strict and partially encoded only in comments and assertions; misuse by importers/exporters can deadlock or corrupt state.
- `CONFIG_DMABUF_DEBUG` materially changes SG-table behavior to catch importer abuse; code relying on hidden page metadata will fail only in debug builds.
- Poll callback lifecycle is delicate; the release path contains `BUG_ON()` checks specifically for callback/refcount imbalance.
- Dynamic and static attachments have different synchronization expectations, which is a common source of subtle importer bugs.

## Test/build signals
- Build signal: this is always part of the DMA-BUF core object set.
- Runtime signal: exported buffers appear in the global list and optionally in `debugfs` `bufinfo`.
- Runtime signal: sync-related ioctls are conditionally present only when `CONFIG_SYNC_FILE` is enabled.
- Debug signal: tracepoints and optional debug SG wrapping provide strong observability for exporter/importer issues.
