# Research: sources/linux/arch/arm/xen/p2m.c

## Purpose
This file maintains the ARM Xen physical-to-machine (P2M) mapping for foreign pages using a red-black tree keyed by guest PFN ranges. It supports grant-mapped memory and DMA translations for Xen guests.

## Important APIs/data structures
- `struct xen_p2m_entry` with `pfn`, `mfn`, `nr_pages`, and `rbnode_phys`.
- Global map state:
  - `rwlock_t p2m_lock`
  - `struct rb_root phys_to_mach`
- Mapping helpers:
  - `xen_add_phys_to_mach_entry()`
  - `__pfn_to_mfn()`
  - `__set_phys_to_machine_multi()`
  - `__set_phys_to_machine()`
- Grant-map integration:
  - `set_foreign_p2m_mapping()`
  - `clear_foreign_p2m_mapping()`
- Initialization:
  - `p2m_init()`

## Control flow
- `p2m_init()` initializes the tree lock at `arch_initcall` time.
- `__set_phys_to_machine_multi()` is the central mutator. For valid MFNs it allocates a new tree node, records a PFN range to MFN range mapping, and inserts it under write lock. For `INVALID_P2M_ENTRY` it searches the containing range, removes the node, and frees it.
- `__pfn_to_mfn()` looks up a PFN under read lock, returning the mapped MFN plus offset within the stored range or `INVALID_P2M_ENTRY` if absent.
- `set_foreign_p2m_mapping()` is called after successful grant-table mappings; it writes PFN->MFN entries for each mapped page and forcibly unmaps any slot whose P2M insertion fails.
- `clear_foreign_p2m_mapping()` clears those PFN mappings during unmap.

## Dependencies
- Linux rbtree and locking primitives.
- Xen grant-table, page, and SWIOTLB interfaces.
- Exported symbols are consumed by other Xen/ARM components.

## Integration points
- Serves DMA and foreign-page address translation for ARM Xen.
- Called from grant-table mapping flows and potentially by generic Xen address translation helpers.

## Risks
- The structure stores range nodes but removal is by containing node, so partial-range invalidation semantics are limited; callers must align with that model.
- Tree integrity and lock coverage are critical because these mappings sit on I/O and grant-sharing paths.
- Failure to insert a grant mapping triggers immediate hypercall unmap; that recovery path must stay reliable.

## Test/build signals
- Build signal is successful linkage and export of `phys_to_mach`, `__pfn_to_mfn`, and `__set_phys_to_machine*`.
- Runtime signals include stable grant-map/unmap behavior and correct DMA/P2M translation for foreign pages.
