# Research: sources/linux/drivers/accel/amdxdna/amdxdna_ubuf.c

## Purpose
- Converts userspace virtual-address ranges into a dma-buf backed by long-term pinned pages so AMD XDNA can import raw user memory as shared BOs.

## Important APIs/Data Structures
- Exported creator: `amdxdna_get_ubuf()`.
- dma-buf ops: `amdxdna_ubuf_map()`, `amdxdna_ubuf_unmap()`, `amdxdna_ubuf_release()`, `amdxdna_ubuf_mmap()`, `amdxdna_ubuf_vmap()`, `amdxdna_ubuf_vunmap()`.
- Main state: `struct amdxdna_ubuf_priv` with pinned pages, page count, and owning `mm_struct`.

## Control Flow
- `amdxdna_get_ubuf()` validates page alignment and total size for each VA entry, enforces `RLIMIT_MEMLOCK`, allocates the page-pointer array, then pins each range with `pin_user_pages_fast(..., FOLL_WRITE | FOLL_LONGTERM, ...)`.
- On success it exports a dma-buf whose map op builds an SG table from the pinned pages and DMA-maps it for an attachment.
- Mmap uses a custom fault handler that inserts PFNs page-by-page; vmap creates a temporary linear kernel mapping with `vmap()`.
- Release unpins pages, updates `mm->pinned_vm`, drops the `mm_struct`, and frees bookkeeping.

## Dependencies
- Depends on DRM UAPI VA-entry definitions, dma-buf export infrastructure, and Linux long-term page pinning support.
- Called by `amdxdna_gem.c` when userspace requests a share BO from a VA table instead of an existing dma-buf fd.

## Integration Points
- Provides one of the import paths that feed into the generic GEM and dma-buf handling layer.
- The long-term pinned memory becomes subject to later HMM registration when mapped through the GEM layer.

## Risks
- Long-term page pins are expensive and interact with memory management constraints; leaks here would permanently pin user memory.
- The code trusts that every pinned page range is writable and suitable for DMA, so misuse from userspace can fail late in map or execution paths.

## Test/Build Signals
- Build signals: successful linkage against dma-buf, SG-table, and GUP helpers.
- Runtime signals: valid dma-buf export from VA tables, correct mmap of imported user memory, and no `pinned_vm` leaks after BO teardown.
