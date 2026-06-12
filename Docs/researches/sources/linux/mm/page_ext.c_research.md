# Research: sources/linux/mm/page_ext.c

## Purpose

`page_ext.c` manages optional per-page extension storage outside `struct page`. This lets debugging, accounting, and validation features attach extra data to each physical page without permanently enlarging `struct page` for all kernels and boots.

The file decides whether page extensions are needed, computes the total extension size and per-client offsets, allocates extension arrays for flatmem or sparsemem layouts, handles memory hotplug allocation/free, and provides lookup/get/put APIs with RCU lifetime protection.

## Important APIs/Data Structures

The main public APIs are `page_ext_init_flatmem()`, `page_ext_init_flatmem_late()`, `page_ext_init()`, `pgdat_page_ext_init()`, `page_ext_lookup()`, `page_ext_get()`, `page_ext_from_phys()`, and `page_ext_put()`.

The key data structure is `struct page_ext`, plus `struct page_ext_operations` entries supplied by clients. The operations array can include page owner, page idle shared flags, memory allocation profiling tags, page table checking, and IOMMU debug page allocation depending on configuration.

Global state includes `page_ext_size`, `total_usage`, and `early_page_ext`. In sparsemem builds, section pointers use the low-bit marker `PAGE_EXT_INVALID` to temporarily invalidate extension storage during hot-remove.

Important helpers are `invoke_need_callbacks()`, `invoke_init_callbacks()`, `get_entry()`, `lookup_page_ext()`, `alloc_node_page_ext()`, `init_section_page_ext()`, `online_page_ext()`, `offline_page_ext()`, and `page_ext_callback()`.

## Control Flow

Initialization starts by calling `invoke_need_callbacks()`. The first pass checks whether any client needs shared flags and reserves `sizeof(struct page_ext)` if so. The second pass calls each client's `need()` callback, assigns its data offset, adds its requested size to `page_ext_size`, and records whether any extension storage is needed at all.

In non-sparse memory builds, `page_ext_init_flatmem()` allocates one node-level extension area per online node using memblock. It includes padding for node ranges not aligned to `MAX_ORDER_NR_PAGES`, stores the base in `NODE_DATA(nid)->node_page_ext`, accounts boot memmap pages, and panics on allocation failure. Late flatmem initialization only invokes client init callbacks.

In sparsemem builds, `page_ext_init()` iterates memory nodes and sections, initializes each valid section through `init_section_page_ext()`, registers a hotplug notifier, logs total allocation, and invokes client init callbacks. Each section stores a biased base pointer so `get_entry(page_ext, pfn)` can compute the extension directly from a PFN.

Memory online calls `online_page_ext()`, which section-aligns the PFN range and allocates per-section extension tables. On failure it rolls back already allocated sections. Memory offline calls `offline_page_ext()`, which invalidates section pointers, waits for pre-existing RCU readers with `synchronize_rcu()`, and then frees the backing storage.

Lookup is split by memory model. Flatmem derives an index from the page's PFN relative to the rounded-down node start. Sparsemem reads the section's biased `page_ext` pointer and rejects null or invalid-marked pointers. Public `page_ext_lookup()` expects the caller to hold RCU, while `page_ext_get()` acquires RCU and returns a stable pointer until `page_ext_put()`.

`page_ext_from_phys()` validates the physical address by converting it to an online page first, returning NULL for MMIO, holes, offline memory, and device-style invalid cases.

## Dependencies

The file depends on core MM, sections, memblock, memory hotplug, vmalloc, kmemleak, RCU, and client headers such as page owner, page idle, page table check, allocation tagging, and IOMMU debug page allocation.

Large portions are conditional on `CONFIG_SPARSEMEM`, `CONFIG_PAGE_OWNER`, `CONFIG_PAGE_IDLE_FLAG`, `CONFIG_64BIT`, `CONFIG_MEM_ALLOC_PROFILING`, `CONFIG_PAGE_TABLE_CHECK`, `CONFIG_IOMMU_DEBUG_PAGEALLOC`, and `CONFIG_MEM_ALLOC_PROFILING_DEBUG`.

The `early_page_ext` boot parameter can force early allocation. Debug allocation profiling can also default early allocation on so page tags are available before the first page allocation.

## Integration Points

Clients integrate through `struct page_ext_operations`: `need()` gates allocation, `size` requests per-page private storage, `offset` receives the assigned offset, `need_shared_flags` requests the base shared flag field, and `init()` runs after all storage is ready.

Page owner, page idle, page table check, allocation tagging, and IOMMU debug code use page extension storage to track metadata without changing `struct page`. Public lookup APIs are the common access layer for those clients.

The memory-hotplug notifier integrates extension allocation and teardown with section online/offline. RCU protects readers while offline invalidates and frees section extension arrays.

Boot-time integration differs by memory model: flatmem uses memblock allocation, while sparsemem can use exact page allocation or vmalloc fallback via `alloc_page_ext()`.

## Risks

The offset calculation in `invoke_need_callbacks()` is order-sensitive. Client sizes and shared flag requirements must remain consistent or extensions can overlap or be read at the wrong offset.

Sparsemem stores biased pointers rather than raw allocation addresses. Freeing must reconstruct the real base with `get_entry(base, pfn)`, and invalid markers must be removed before doing so. Pointer arithmetic bugs here can free the wrong address or produce invalid lookups.

Hot-remove is RCU-sensitive. The invalidate, synchronize, free sequence prevents use-after-free; weakening that sequence would expose readers to freed extension memory.

Early boot has windows where allocator sanity checks can ask for page extensions before arrays exist. Lookup functions deliberately return NULL in those cases, so clients must tolerate missing extensions.

Allocation failure is fatal during boot initialization and an error during hotplug online. The sparsemem allocator can fall back from exact page allocation to `vzalloc_node()`, which changes the free path and kmemleak handling.

## Test/Build Signals

Build coverage should include flatmem and sparsemem configurations, plus combinations of the client features that contribute page extension operations. Memory hotplug builds should exercise online rollback and offline invalidation/free.

Runtime signals include boot logs reporting allocated page extension bytes, allocation failure messages, hotplug notifier errors, NULL returns from lookup/get in early or offline memory windows, and RCU misuse warnings if callers sleep or release protection incorrectly.

Functional validation should check that each enabled client receives a stable offset, can read/write its per-page data, survives memory online/offline, and handles `page_ext_get()` returning NULL.
