# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_adapter.h

## Purpose
This header defines adapter-wide shared state for the ice driver and declares the reference-counted get/put API used by PFs to share that state.

## Important APIs/Data Structures
- `struct ice_port_list` stores a list head and mutex for adapter port tracking.
- `struct ice_adapter` stores a refcount, PTP GLTSYN_TIME spinlock, Tx queue context spinlock, optional control PF pointer, shared port list, and cached 64-bit adapter index.
- `ice_adapter_get()` obtains or creates a shared adapter for a PCI device.
- `ice_adapter_put()` releases a PF's adapter reference.

## Control Flow
The header describes a simple ownership model: each PF gets a reference during setup and puts it during teardown. The implementation frees the adapter when the last PF reference is released.

## Dependencies
It includes Linux type, spinlock, and refcount type headers and forward-declares `struct pci_dev` and `struct ice_pf`. List and mutex fields require including translation units to have appropriate kernel definitions available.

## Integration Points
`struct ice_pf` stores a pointer to `struct ice_adapter`. PTP code, Tx queue context code, and adapter port-list management use the shared locks and list. Probe/remove paths use the declared get/put API.

## Risks
The adapter object spans multiple PF lifetimes, so users must avoid storing per-PF resources without proper removal before the final put. Port-list operations require the embedded mutex. Shared spinlocks must be used consistently for the hardware registers they protect.

## Test/Build Signals
Compile-time signals are successful inclusion in PF and adapter implementation code. Runtime signals include shared adapter state across PFs, proper final cleanup, and no lockdep or refcount warnings.
