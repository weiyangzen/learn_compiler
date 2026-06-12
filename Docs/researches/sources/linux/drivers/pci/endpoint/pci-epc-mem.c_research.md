# Research: sources/linux/drivers/pci/endpoint/pci-epc-mem.c

## Purpose
`pci-epc-mem.c` manages physical address windows owned by an endpoint controller. It provides bitmap-backed allocation and freeing of EPC address space used by endpoint functions to map remote PCI/root-complex addresses into local CPU-visible memory.

## Important APIs/Data Structures
The main data structures are `struct pci_epc_mem_window`, which describes a physical base, size, and page size, and `struct pci_epc_mem`, which wraps one window with a bitmap, page count, and mutex. `epc->windows`, `epc->mem`, and `epc->num_windows` store the controller's initialized windows.

Exported APIs are `pci_epc_multi_mem_init()`, `pci_epc_mem_init()`, `pci_epc_mem_exit()`, `pci_epc_mem_alloc_addr()`, and `pci_epc_mem_free_addr()`.

## Control Flow
Initialization validates the supplied windows, allocates the `epc->windows` array, normalizes page size to at least `PAGE_SIZE`, computes the page count and bitmap size for each window, initializes a per-window lock, and stores all windows on the EPC. The single-window init helper wraps this path.

Allocation scans each initialized window that can fit the requested size, aligns the request to the window page size, computes a bitmap order, reserves a free bitmap region under lock, calculates the physical address, and maps it with `ioremap()`. If mapping fails, the bitmap region is released and allocation continues to the next window.

Freeing finds the window containing the supplied physical address, unmaps the virtual address, recomputes the bitmap page/order from the physical address and aligned size, and releases the bitmap region under lock.

## Dependencies
The file depends on `ioremap()`/`iounmap()`, bitmap allocation helpers, mutexes, size alignment helpers, and the endpoint controller data model from `linux/pci-epc.h`.

## Integration Points
`pci-epc-core.c` uses these helpers inside `pci_epc_mem_map()`. EPF drivers such as the test and virtual NTB drivers call EPC memory allocation directly or indirectly to build outbound windows and temporary mappings.

## Risks
Window page size must be a power-of-two value compatible with `ilog2()`. Allocation returns `NULL` rather than an error code, so callers need their own diagnostic context. Freeing logs and returns if no matching window is found, leaving potential bitmap/mapping imbalance if callers pass an incorrect physical address. The bitmap order is based on aligned size, so free size must match allocation size semantics.

## Test/Build Signals
Build signals include successful use of bitmap, io mapping, and endpoint headers. Runtime signals include successful EPC memory initialization by a controller driver, non-NULL `pci_epc_mem_alloc_addr()` returns, correct physical address ranges within configured windows, and absence of `failed to get matching window` messages during cleanup.
