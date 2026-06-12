# Research: sources/linux/include/xen/interface/hvm/hvm_op.h

## Purpose
This header defines selected HVM hypercall operation numbers and argument structures for parameter access, page-table teardown hints, memory type queries, and x86 event-channel upcall vector configuration.

## Important APIs/Data Structures
`HVMOP_set_param` and `HVMOP_get_param` use `struct xen_hvm_param` with `domid`, `index`, and `value`. `HVMOP_pagetable_dying` uses `struct xen_hvm_pagetable_dying` to identify a guest physical top-level page table. `enum hvmmem_type_t` defines RAM read-write, RAM read-only, and device-model MMIO memory types, queried by `struct xen_hvm_get_mem_type`. On x86, `HVMOP_set_evtchn_upcall_vector` uses `struct xen_hvm_evtchn_upcall_vector`.

## Control Flow
Callers issue an HVM operation with an operation number and one of these structs. Get-style operations return values through the same struct. The page-table dying operation is a notification from PV drivers rather than a query. The upcall vector operation overrides domain-global callback delivery for a vCPU.

## Dependencies
It includes `xen/interface/xen.h` for `domid_t`, `aligned_u64`, and guest-handle macros. Some declarations are architecture-gated for x86.

## Integration Points
`hvm/params.h` supplies the parameter indices used with `xen_hvm_param`. Event-channel delivery integrates with feature probing for callback-vector support. Memory type information informs emulation and MMIO handling.

## Risks
Using the wrong parameter index or domain id can alter another domain only if privileged and can break guest boot. x86-only vector configuration must be guarded by architecture and feature support. Memory-type users must treat returned `mem_type` as an ABI value, not an internal enum that can be freely extended without checks.

## Test/Build Signals
Builds should verify x86 and non-x86 conditional declarations. Runtime tests should cover get/set parameter round trips, invalid domain permissions, page-table dying hints, and event-channel vector delivery when supported.
