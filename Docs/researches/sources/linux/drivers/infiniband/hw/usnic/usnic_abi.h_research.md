# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_abi.h

## Purpose
This header defines the kernel/userspace ABI for usNIC uverbs operations, especially QP group creation.

## Important APIs/Data Structures
Important constants are `USNIC_UVERBS_ABI_VERSION`, maximum WQ/RQ/CQ arrays, and `enum usnic_transport_type`. `struct usnic_transport_spec` carries either a custom RoCE port or UDP socket fd. `struct usnic_ib_create_qp_cmd` is userspace input, and `struct usnic_ib_create_qp_resp` returns VF ID, QP group ID, BAR mapping data, resource indices, selected transport, and reserved space.

## Control Flow
This header has no executable flow. At runtime, `usnic_ib_create_qp` copies and validates `usnic_ib_create_qp_cmd`, while `usnic_ib_fill_create_qp_resp` fills `usnic_ib_create_qp_resp` for userspace.

## Dependencies
It relies on fixed-width integer types from kernel headers included by users. The transport enum is also used by forwarding, QP group, debugfs, and transport helper files.

## Integration Points
The ABI version is assigned to `.uverbs_abi_ver` in the usNIC device ops. The transport spec drives QP group flow creation, and the response tells userspace which VF BAR and hardware queues to mmap/use.

## Risks
This file is ABI-sensitive. Reordering fields, changing enum values, or shrinking arrays can break existing userspace. The reserved fields help future extension but do not remove compatibility obligations.

## Test/Build Signals
Build signals include consistent structure use by `usnic_ib_verbs.c` and `usnic_ib_qp_grp.c`. Runtime signals are successful create-QP uverbs calls from a userspace provider matching ABI version 4.
