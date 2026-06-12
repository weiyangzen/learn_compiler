# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_vnic.h

## Purpose
This header defines the public usNIC virtual NIC resource model. It gives consumers a typed view of vNIC hardware resources and declares APIs for allocation, release, introspection, and PCI/BAR access.

## Important APIs/Data Structures
`USNIC_VNIC_RES_TYPES` is an X-macro table mapping usNIC resource names to underlying `vnic_res_type` values and printable descriptions. It generates `enum usnic_vnic_res_type` entries for EOL, WQ, RQ, CQ, INTR, and MAX. `struct usnic_vnic_res` describes one hardware resource; `struct usnic_vnic_res_chunk` groups resources and tracks counts; `struct usnic_vnic_res_spec` stores desired counts by type. Functions include `usnic_vnic_get_resources()`, `usnic_vnic_put_resources()`, `usnic_vnic_check_room()`, `usnic_vnic_res_free_cnt()`, `usnic_vnic_alloc()`, and `usnic_vnic_free()`.

## Control Flow
The header models a lifecycle where a PCI-backed vNIC is allocated, callers check room or request chunks by type/count/owner, use returned resource control pointers, then return chunks and free the vNIC.

## Dependencies
It includes `linux/pci.h` and the Cisco `vnic_dev.h` interface. The concrete `struct usnic_vnic` is opaque to users.

## Integration Points
It is consumed by usNIC IB, QP group, debug, and forwarding logic that needs queue and interrupt controller handles without depending directly on lower-level `vnic_dev` structures.

## Risks
The enum is generated from an X-macro; changing order or sentinel values affects array indexing in the implementation. Returned chunks contain pointers owned by the vNIC and must not outlive it.

## Test/Build Signals
Header consistency is checked by compiling `usnic_vnic.c` and consumers. Integration tests should verify all enum values map to expected Cisco `RES_TYPE_*` constants and that callers handle `ERR_PTR()` returns from allocation.
