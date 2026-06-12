# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_verbs.c

## Purpose
This file implements PVRDMA RDMA core verbs that are not object-specific enough for the CQ/QP/SRQ/MR files: device/port queries, GID/P_Key lookup, port modify, user context allocation and mmap, PD allocation, and AH creation/destruction.

## Important APIs/Data Structures
Public functions include `pvrdma_query_device()`, `pvrdma_query_port()`, `pvrdma_query_gid()`, `pvrdma_query_pkey()`, `pvrdma_port_link_layer()`, `pvrdma_modify_port()`, `pvrdma_alloc_ucontext()`, `pvrdma_dealloc_ucontext()`, `pvrdma_mmap()`, `pvrdma_alloc_pd()`, `pvrdma_dealloc_pd()`, `pvrdma_create_ah()`, and `pvrdma_destroy_ah()`.

## Control Flow
Query-device copies capability fields from `dev->dsr->caps` and sets RDMA core feature flags. Query-port/P_Key post device commands; query-GID reads the software GID table. User-context allocation checks active state, allocates a UAR, sends `CREATE_UC`, stores a context handle, and returns QP table size to userspace. Mmap maps exactly one UAR page. PD allocation/deallocation use create/destroy PD commands and maintain counters. AH creation validates RoCE GRH attributes, rejects multicast, reserves AH count, and builds a PVRDMA address vector.

## Dependencies
It depends on command posting, UAR allocation, device capabilities, RDMA core/uverbs helpers, address helpers, and conversion routines from `pvrdma_misc.c`/`pvrdma.h`.

## Integration Points
`pvrdma_main.c` registers these functions in `ib_device_ops`. Other object files depend on PD handles and user context handles created here.

## Risks
`pvrdma_query_device()` assumes `uhw` is non-null. UAR mmap accepts only one-page mappings. AH support requires RoCE GRH and excludes multicast addresses. Device active state gates user context creation.

## Test/Build Signals
Signals include successful `ibv_query_device`, `ibv_query_port`, userspace context open/mmap, PD create/destroy, and AH create/destroy against a paired VMXNET3-backed PVRDMA device.
