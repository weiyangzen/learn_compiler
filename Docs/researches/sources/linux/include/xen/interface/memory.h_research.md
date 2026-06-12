# Research: sources/linux/include/xen/interface/memory.h

## Purpose
`memory.h` defines Xen memory-operation ABI commands and argument structures for reservation changes, memory exchange, physmap manipulation, memory maps, and resource acquisition.

## Important APIs/data structures
- `struct xen_memory_reservation` is used by `XENMEM_increase_reservation`, `decrease_reservation`, and `populate_physmap`.
- `struct xen_memory_exchange` atomically replaces one set of extents with another.
- `struct xen_machphys_mfn_list` and `struct xen_machphys_mapping` expose machine-to-physical mapping metadata where implemented.
- `struct xen_add_to_physmap`, `xen_add_to_physmap_range`, and `xen_remove_from_physmap` alter guest pseudo-physical mappings.
- `struct xen_memory_map` returns pseudo-physical or machine memory maps.
- `struct xen_mem_acquire_resource` lets a tools domain map guest resources such as ioreq server or grant table pages.

## Control flow
Callers fill a command-specific structure, pass it to `HYPERVISOR_memory_op`, and interpret either a negative errno or a count/status value. Reservation calls pass extent arrays through guest handles. Range add/acquire operations can return per-frame errors and partial completion state that callers must unwind.

## Dependencies
The header relies on Xen public types such as `xen_pfn_t`, `xen_ulong_t`, `domid_t`, and `GUEST_HANDLE`. Linux includes `spinlock.h` here only to satisfy local type/context requirements.

## Integration points
Linux Xen ballooning, memory hotplug, grant-table setup, foreign mapping, PV MMU setup, and userspace tooling all depend on these command numbers and layouts.

## Risks
Confusing MFN, GMFN, GPFN, and GFN fields can map or free the wrong memory. Some operations allow partial success, so cleanup must check output counts and per-entry errors. Privileged operations must validate `domid` and resource ownership.

## Test/build signals
Build signals come from Xen memory-management code compiling against these definitions. Runtime signals include successful balloon reservation changes, valid memory maps, correct grant/ioreq resource mapping, and absence of partial-map leaks after `-EIO` or per-frame errors.
