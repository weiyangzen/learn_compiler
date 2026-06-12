# Research: sources/linux/include/xen/xen-front-pgdir-shbuf.h

## Purpose
`xen-front-pgdir-shbuf.h` declares a frontend helper for page-directory-based shared buffers exchanged with Xen backends via grant references.

## Important APIs/data structures
- `struct xen_front_pgdir_shbuf` tracks grant refs, the page directory, shared pages, XenBus device, backend map handles, and operation mode.
- `struct xen_front_pgdir_shbuf_cfg` provides allocation inputs: XenBus device, page count, page array, caller-owned state object, and backend-allocation mode.
- APIs include `xen_front_pgdir_shbuf_alloc()`, `get_dir_start()`, `map()`, `unmap()`, and `free()`.

## Control flow
A frontend fills the config, allocates the page-directory shared buffer, publishes the starting directory grant reference to its backend, maps backend-provided pages when `be_alloc` is used, and unmaps/frees resources during teardown.

## Dependencies
The header includes `linux/kernel.h` and `xen/grant_table.h`; it also depends on `struct xenbus_device`, `struct page`, `grant_ref_t`, and `grant_handle_t`.

## Integration points
It is intended for Xen frontends needing multi-page shared buffers without inventing per-driver grant-directory protocols. XenBus supplies the control path, while grant tables supply mapping permissions.

## Risks
Grant-reference counts differ between frontend-allocated and backend-allocated modes. Failing to unmap backend handles or free grant refs leaks Xen resources. The caller owns the `pgdir` object storage, so lifetime must outlive operations.

## Test/build signals
Build signals are frontend drivers resolving these declarations. Runtime signals include a valid directory start grant ref, successful backend mapping/unmapping, and no grant-table leaks on device removal.
