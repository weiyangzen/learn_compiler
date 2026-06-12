# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_ib_verbs.c

## Purpose
This file implements the usNIC RDMA verbs callbacks registered in `usnic_ib_main.c`. It exposes device/port/GID queries, PD/CQ/QP/MR/ucontext lifecycle, and mmap support for VF BARs.

## Important APIs/Data Structures
Public callbacks include `usnic_ib_query_device`, `usnic_ib_query_port`, `usnic_ib_query_qp`, `usnic_ib_query_gid`, `usnic_ib_alloc_pd`, `usnic_ib_create_qp`, `usnic_ib_modify_qp`, `usnic_ib_reg_mr`, `usnic_ib_alloc_ucontext`, and `usnic_ib_mmap`. It defines `min_transport_spec` for transport resource requirements and uses ABI structs `usnic_ib_create_qp_cmd/resp`.

## Control Flow
Device and port queries report capabilities based on PF/VF resource counts and forwarding state. PD allocation creates a UIOM IOMMU domain. QP creation copies userspace transport input, validates UD-only semantics, computes CQ resource needs, finds a VF with resources, creates a QP group, returns VF BAR/resource indices to userspace, and links the QP group into the ucontext. QP destroy transitions to RESET and tears down the group. MR registration pins/maps user memory through UIOM. mmap maps BAR0 of a VF associated with the context and selected by `vm_pgoff`.

## Dependencies
It depends on RDMA uverbs/address helpers, usNIC ABI/core/common/QP group/forwarding/logging/UIOM/transport modules, VNIC BAR/resource helpers, and kernel VM remapping APIs.

## Integration Points
The file is bound into `usnic_dev_ops` by `usnic_ib_main.c`. It delegates resource-heavy QP work to `usnic_ib_qp_grp.c`, memory mapping to `usnic_uiom.c`, transport parsing to `usnic_transport.c`, and forwarding state to `usnic_fwd.c`.

## Risks
Create-QP is sensitive to user ABI validation, VF sharing, PD/device attachment, and cleanup after partial response-copy failures. mmap authorizes mapping by scanning QP groups in the context, so stale context links or VF IDs would be dangerous. The CQ verbs are minimal because userspace owns queues.

## Test/Build Signals
Runtime signals include successful `ibv_query_device/port/gid`, PD/CQ/QP creation, QP transitions, MR register/deregister, and VF BAR mmap from userspace. Invalid transport types, non-UD QPs, wrong mmap lengths, and unsupported CQ flags should fail cleanly.
