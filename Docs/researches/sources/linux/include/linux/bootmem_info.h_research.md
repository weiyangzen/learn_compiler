# Research: sources/linux/include/linux/bootmem_info.h

## Purpose
This header describes how memory-hotplug bootmem metadata is encoded in `struct page` and provides helpers for freeing bootmem-backed metadata pages. It abstracts configurations that track bootmem info per node from configurations that use simple reserved-page freeing.

## Important APIs and Data Structures
- `enum bootmem_type` defines low-bit tags stored in `page->private`: `SECTION_INFO`, `MIX_SECTION_INFO`, and `NODE_INFO`.
- With `CONFIG_HAVE_BOOTMEM_INFO_NODE`, APIs register node and memmap bootmem metadata, acquire and release bootmem page references, and decode `bootmem_type()` and `bootmem_info()`.
- `free_bootmem_page()` checks the page refcount and releases only section-info page types through `put_page_bootmem()`.
- Without `CONFIG_HAVE_BOOTMEM_INFO_NODE`, registration and reference helpers are no-ops, `bootmem_type()` defaults to `SECTION_INFO`, `bootmem_info()` returns zero, and `free_bootmem_page()` informs kmemleak and frees the reserved page.

## Control Flow
Memory initialization registers bootmem metadata for pgdat nodes and section memmaps. Pages allocated from memblock and reserved in the memmap are later passed to `free_bootmem_page()`. In the node-aware path, the helper validates expected refcount and type before calling `put_page_bootmem()`. In the fallback path, it frees the physical range from kmemleak tracking and returns the reserved page to the buddy allocator.

## Dependencies
The header includes `linux/mm.h` for page, pgdat, and page allocator helpers, plus `linux/kmemleak.h` for leak-tracking updates. It depends on `CONFIG_HAVE_BOOTMEM_INFO_NODE` for the full metadata-tracking implementation.

## Integration Points
It integrates memory hotplug section metadata, memblock allocations, sparsemem/memmap setup, kmemleak, and the buddy allocator. The low-bit `page->private` encoding is an implicit contract with the corresponding memory-hotplug implementation.

## Risks
Incorrect `page->private` tagging can make `free_bootmem_page()` release the wrong metadata or trigger `VM_BUG_ON_PAGE()`. The node-aware path requires a page refcount of exactly 2. The fallback path bypasses bootmem metadata accounting entirely, so callers must be compiled under the intended configuration. Bit packing assumes the lower four bits are available for the type tag.

## Test/Build Signals
Build coverage should include kernels with and without `CONFIG_HAVE_BOOTMEM_INFO_NODE`. Runtime signals include successful memory hotplug add/remove, sparsemem section metadata lifecycle, no page refcount assertions, no kmemleak false positives for freed bootmem pages, and correct buddy allocator accounting after metadata release.
