# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_uiom.c

## Purpose
This file implements usNIC user I/O memory management. It allocates IOMMU protection domains, pins user pages, maps them into an IOMMU domain, tracks mapped intervals, and attaches/detaches VF devices to PDs.

## Important APIs/Data Structures
Public APIs are `usnic_uiom_alloc_pd`, `usnic_uiom_dealloc_pd`, `usnic_uiom_attach_dev_to_pd`, `usnic_uiom_detach_dev_from_pd`, `usnic_uiom_get_dev_list`, `usnic_uiom_free_dev_list`, `usnic_uiom_reg_get`, and `usnic_uiom_reg_release`. Important structures are `usnic_uiom_pd`, `usnic_uiom_reg`, `usnic_uiom_chunk`, and `usnic_uiom_dev`.

## Control Flow
PD allocation creates an IOMMU paging domain and installs a fault handler. MR registration allocates a UIOM region, pins user pages with long-term GUP, computes intervals not already mapped, maps physically contiguous runs into the IOMMU domain, inserts the interval into the PD tree, and returns the region. Release removes intervals, unmaps pages, unpins pages with dirty handling, updates pinned VM accounting, drops the owning mm, and frees the region. Device attach/detach binds PCI devices to the domain and maintains a device list used for VF sharing.

## Dependencies
It depends on Linux MM/GUP, DMA/IOMMU APIs, scheduler/mm ownership, hugetlb, workqueue/list helpers, RDMA verbs, usNIC logging, and the usNIC interval tree helper header.

## Integration Points
`usnic_ib_verbs.c` allocates/deallocates PDs and registers/deregisters MRs through this file. `usnic_ib_qp_grp.c` attaches a VF device to a PD when the first QP group uses that VF and detaches it when the last one is destroyed. VF sharing uses `usnic_uiom_get_dev_list`.

## Risks
This is a high-risk memory-management path. It forces mappings writable to avoid unsafe permission upgrades, so access semantics are broader than requested. Error cleanup must balance page pins, interval tree state, IOMMU mappings, mm references, and device attachments. Mapping/unmapping is page-granular and lock-protected by `pd->lock`.

## Test/Build Signals
Build requires current IOMMU and GUP APIs. Runtime signals include successful MR registration under memlock limits, IOMMU attach requiring cache coherency, clean deregistration without pinned-page leaks, and IOMMU fault logs when hardware accesses unmapped addresses.
