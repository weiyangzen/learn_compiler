# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_adapter.c

## Purpose
This file manages shared `struct ice_adapter` objects used by multiple PFs belonging to the same adapter. It provides indexed lookup, allocation, reference counting, and cleanup for adapter-wide resources such as shared PTP and Tx queue context locks.

## Important APIs/Data Structures
- `ice_adapters` is a global xarray of shared adapter objects.
- `ice_adapters_mutex` serializes xarray lookup, insertion, removal, and reference count transitions.
- `ICE_ADAPTER_FIXED_INDEX` marks special fixed indices, and `ICE_ADAPTER_INDEX_E825C` is used for E825C devices that cannot share by DSN.
- `ice_adapter_index()` maps a PCI device to a stable 64-bit adapter identity.
- `ice_adapter_xa_index()` compresses the 64-bit identity into an xarray index, with XOR folding on 32-bit systems.
- `ice_adapter_get()` and `ice_adapter_put()` are the public reference-management APIs.

## Control Flow
- `ice_adapter_get()` computes the index, locks the global mutex, reuses an existing adapter when present, or reserves the xarray slot, allocates and initializes a new adapter, and stores it.
- `ice_adapter_new()` zero-allocates the object, caches the 64-bit index, initializes spinlocks, refcount, port-list mutex, and port list.
- `ice_adapter_put()` computes the same index, locks the mutex, decrements the refcount, erases the xarray entry when it reaches zero, then frees the adapter after dropping the global mutex.
- `ice_adapter_free()` asserts the port list is empty, destroys the port-list mutex, and frees memory.

## Dependencies
The file depends on Linux cleanup guards, mutexes, PCI IDs, slab allocation, spinlocks, xarray, `ice_adapter.h`, and `ice.h` for device IDs such as E825C variants. It uses `pci_get_dsn()` for most adapter identities.

## Integration Points
PF probe code should call `ice_adapter_get()` and store the result in `pf->adapter`; remove/unwind code should call `ice_adapter_put()`. Other subsystems use adapter fields declared in `ice_adapter.h` for shared PTP register access, Tx queue context access, control PF coordination, and shared port lists.

## Risks
- On 32-bit systems the folded xarray index can collide; the cached 64-bit index warning detects but does not prevent such collisions.
- E825C uses a fixed global index by design, assuming all such PFs in the system are part of the same overall device.
- `xa_store()` return is not checked after a successful reserve and allocation, so this relies on the reserved slot and GFP allocation assumptions.
- Adapter free warns if ports remain linked, so users must detach ports before the final put.

## Test/Build Signals
Build signals include availability of cleanup guards and xarray APIs. Runtime signals include multiple PFs sharing one adapter reference, reference count decrement freeing only after the final put, no xarray warnings, and no non-empty port-list warning at unload.
