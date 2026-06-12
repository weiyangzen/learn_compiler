# Research: sources/linux/mm/bootmem_info.c

## Purpose

`bootmem_info.c` tracks boot-time memory metadata pages so memory hotplug can later release reserved bootmem structures safely. It marks pages backing node and section metadata with encoded bootmem ownership information and frees them when their reference count drops to the final reserved-page reference.

## Important APIs and Data Structures

- `get_page_bootmem()` encodes an `info` value and `bootmem_type` into `page_private()`, sets `PagePrivate`, and increments the page reference.
- `put_page_bootmem()` validates the bootmem type, decrements the page reference, clears private state at the final metadata reference, informs kmemleak, and frees the reserved page.
- `register_page_bootmem_info_node()` registers pages backing a `pglist_data` and each valid memory section for a node.
- `register_page_bootmem_info_section()` registers section usage metadata and, when needed, vmemmap memmap pages for a sparsemem section.

## Control Flow

During boot-time node registration, the node's `pglist_data` pages are marked as `NODE_INFO`. The function then walks section-aligned PFNs in the node range; for valid PFNs belonging to that node, it registers section metadata as `MIX_SECTION_INFO` and delegates memmap registration if the vmemmap section was not preinitialized. Later, hotplug teardown calls `put_page_bootmem()` to release these metadata pages when safe.

## Dependencies

The file depends on page flags/refcounts, memblock-era memory metadata, sparse memory sections, memory hotplug bootmem type definitions, PFN/section helpers, kmemleak physical-region notifications, and reserved-page freeing.

## Integration Points

Memory hotplug and sparsemem code use these helpers to remember which reserved pages belong to node or section metadata. The Kbuild integration is guarded by `CONFIG_HAVE_BOOTMEM_INFO_NODE`.

## Risks

The encoded `page_private()` layout reserves the low four bits for type, so `type` and `info` are explicitly checked with `BUG_ON()`. Registering the same physical metadata through multiple nodes is avoided by checking `early_pfn_to_nid()`. Incorrect refcount handling can free live boot metadata or leak reserved pages.

## Test and Build Signals

Build signals include successful compilation when `CONFIG_HAVE_BOOTMEM_INFO_NODE` is selected. Runtime signals include correct memory-hotremove behavior, no kmemleak false positives for released bootmem metadata, valid section/node metadata references, and no `BUG_ON()` from invalid bootmem type or oversized encoded info.
