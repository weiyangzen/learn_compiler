# Research: sources/linux/drivers/dma-buf/heaps/system_heap.c

## Purpose
Implements the generic system DMA-BUF heap backed by pages from the buddy allocator, plus an optional `system_cc_shared` variant for confidential-computing shared memory that toggles page encryption state.

## Important APIs/data structures
- `struct system_heap_priv`: backend mode flag (`cc_shared`).
- `struct system_heap_buffer`: exported-buffer state with SG table, attachment list, lock, vmap state, length, heap pointer, and confidentiality mode.
- `struct dma_heap_attachment`: per-importer duplicate SG table and mapped state.
- Allocation helpers:
  - `alloc_largest_available()`
  - `system_heap_allocate()`
- Encryption helpers:
  - `system_heap_set_page_decrypted()`
  - `system_heap_set_page_encrypted()`
- DMA-BUF ops similar to the CMA heap, adjusted for SG-table-backed noncontiguous pages.

## Control flow
Allocation repeatedly pulls the largest available page order from a small preferred-order table, reducing fragmentation and IOMMU pressure. It builds a temporary page list, converts it into an SG table, optionally decrypts all pages for `cc_shared`, then exports the buffer as a DMA-BUF.

Attachment duplicates the SG table structure rather than rebuilding from pages. Map/unmap DMA calls use per-attachment tables and optionally set `DMA_ATTR_CC_SHARED` during mapping. CPU-access hooks synchronize mapped attachments and cached vmaps. `mmap` walks the SG list and remaps pages into the VMA, applying decrypted page protections when needed. `vmap` builds a page array from the SG table and caches the mapping by reference count.

Release frees all pages in the SG table, intentionally leaking any page that cannot be re-encrypted to avoid reusing memory that should remain isolated.

`system_heap_create()` always registers a `system` heap and conditionally registers `system_cc_shared` when memory encryption exists and highmem is not enabled.

## Dependencies
- DMA-BUF core/heap APIs, DMA mapping, scatterlists, VM helpers, page allocation, and confidential-computing memory-encryption helpers.
- Module parameter `mem_accounting` from `dma-heap.c` influences allocation GFP flags.

## Integration points
- Registers heap devices through the generic `dma_heap_add()` API.
- Exports regular DMA-BUFs usable by any importer.
- Interacts with platform confidentiality support through `cc_platform_has()` and encryption attribute helpers.

## Risks
- Noncontiguous allocation can fail under fragmentation, especially for large requests.
- Confidential-memory handling intentionally leaks pages on re-encryption failure, trading memory for safety.
- Mapping attributes differ for `cc_shared` attachments, so importer/device compatibility matters.

## Test/build signals
- Build signal: compiled only with `CONFIG_DMABUF_HEAPS_SYSTEM`.
- Runtime signal: module init should register `system`, and possibly `system_cc_shared`, heap devices.
- Functional signal: exported buffers support mmap/vmap and attachment-specific DMA mapping with optional confidentiality attributes.
