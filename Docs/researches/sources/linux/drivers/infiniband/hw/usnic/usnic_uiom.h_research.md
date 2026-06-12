# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_uiom.h

## Purpose
This header defines the usNIC UIOM data model and API for IOMMU-backed user memory registration.

## Important APIs/Data Structures
It defines access flags, resource limits, page size capability, `struct usnic_uiom_dev`, `struct usnic_uiom_pd`, `struct usnic_uiom_reg`, and `struct usnic_uiom_chunk`. It declares PD allocation, device attach/detach/listing, user memory registration, and registration release functions.

## Control Flow
The header has no executable flow, but the structure layout expresses ownership: PDs hold an IOMMU domain, interval tree, lock, and attached device list; regs hold address/length/offset, pinned chunks, and owning mm.

## Dependencies
It depends on Linux list and scatterlist types and `usnic_uiom_interval_tree.h` for interval tree nodes/root operations.

## Integration Points
The verbs layer exposes these capabilities as RDMA PD and MR operations. QP group code uses the device list and attach/detach functions to share or bind VFs to a PD.

## Risks
Structure fields are tightly coupled to cleanup logic in `usnic_uiom.c`. The header exposes low-level objects to other modules, so callers must not manipulate lists or domains directly outside the API contract.

## Test/Build Signals
Build signals include compatibility with interval tree and IOMMU types. Runtime signals are successful PD/MR lifecycle and correct VF sharing decisions based on attached device lists.
