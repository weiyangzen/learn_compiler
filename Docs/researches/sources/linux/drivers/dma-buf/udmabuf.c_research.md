# Research: sources/linux/drivers/dma-buf/udmabuf.c

## Purpose
`udmabuf.c` exposes a misc device that turns sealed `memfd` or hugetlb-backed ranges into exportable DMA-BUF objects. It is a software bridge between page-backed file memory and DMA-BUF consumers.

## Important APIs/Data Structures
- Module parameters: `list_limit`, `size_limit_mb`.
- `struct udmabuf`: owns pinned folios, per-page offsets, optional cached scatterlist, and the owning misc device.
- DMA-BUF ops:
  - `map_dma_buf` / `unmap_dma_buf`
  - `mmap`
  - `vmap` / `vunmap`
  - `begin_cpu_access` / `end_cpu_access`
  - `release`
- Userspace entry points:
  - `UDMABUF_CREATE`
  - `UDMABUF_CREATE_LIST`

## Control Flow
- Module init registers a misc device named `udmabuf` and forces a 64-bit DMA mask.
- `UDMABUF_CREATE` normalizes a single-range request into the list-based path.
- `udmabuf_create()` validates page alignment, aggregate size limits, and list count, allocates metadata arrays, then iterates each input segment:
  - gets the `memfd`,
  - takes a shared inode lock,
  - checks required/forbidden seals,
  - pins folios with `memfd_pin_folios()`,
  - records folio pointers and offsets page-by-page.
- The populated object is exported through `dma_buf_export()` and converted to an FD with `dma_buf_fd()`.
- Mapping paths either build a transient `sg_table`, map pages into kernel virtual space, or service faults through PFN insertion.

## Dependencies
- DMA-BUF core and reservation locking.
- `memfd`, shmem, and hugetlb helpers.
- Scatterlist/DMA mapping APIs.
- Misc device and UAPI `linux/udmabuf.h`.

## Integration Points
- Upstream clients open `/dev/udmabuf`, issue create IOCTLs, then pass the returned DMA-BUF FD to downstream devices.
- CPU access hooks synchronize a cached `sg_table` against devices.
- The file depends on `memfd` sealing rules to prevent shrinking or writable mutations that would invalidate exported DMA pages.

## Risks
- Export is rejected unless `F_SEAL_SHRINK` is present and write/future-write seals are absent, so caller setup is strict.
- The driver may pin many folios and retain them for the DMA-BUF lifetime; misuse can create memory pressure.
- `vm_fault` does eager prefaulting, but silently ignores prefault failures for untouched pages until later accesses.
- Cached `sg_table` lifetime is tied to CPU access calls and release semantics.

## Test/Build Signals
- Build/runtime signals include module parameters, misc registration, and successful creation of `/dev/udmabuf`.
- No selftests are in this file; success is inferred from working IOCTL creation, `mmap`, and DMA-BUF attachment flows.
