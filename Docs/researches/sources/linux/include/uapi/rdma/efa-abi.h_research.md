# Research: sources/linux/include/uapi/rdma/efa-abi.h

## Purpose
Defines the Amazon Elastic Fabric Adapter userspace RDMA ABI. It describes provider command payloads plus driver-specific ioctl objects and methods for EFA memory-region query support.

## Important APIs/Data Structures
- `EFA_UVERBS_ABI_VERSION` version-tags the interface.
- `struct efa_ibv_alloc_ucontext_cmd/resp`, `efa_ibv_alloc_pd_resp`, `efa_ibv_create_cq/resp`, `efa_ibv_create_qp/resp`, `efa_ibv_create_ah_resp`, and `efa_ibv_ex_query_device_resp` are the resource payloads.
- Enums define command-support flags, CQ/QP creation masks, AH response masks, query-device response masks, EFA memory-region attributes, and `efa_mr_methods`.

## Control Flow
- Allocation begins with a user command requesting a command set, then returns queue and device capability information.
- CQ and QP creation pass user buffer addresses and return queue numbers, doorbells, mmap keys, and optional capability fields gated by masks.
- Driver-specific ioctl methods query memory-region details through the uverbs object namespace.

## Dependencies
- Includes `<linux/types.h>` and `<rdma/ib_user_ioctl_cmds.h>`.

## Integration Points
- Used by the EFA rdma-core provider, kernel EFA driver, and cloud/HPC software using EFA verbs.
- Provider-specific methods integrate into the common uverbs ioctl framework while standard resources still use core verbs objects.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Optional fields are mask-driven; user space must check response masks before reading extended data.
- Queue mmap offsets and doorbell records are central to low-latency operation and must match kernel allocation exactly.

## Test/Build Signals
- Build signal is provider/kernel compilation with matching `EFA_UVERBS_ABI_VERSION`.
- Runtime signals are successful context/CQ/QP allocation, valid mmap of queues, and correct optional feature discovery through query-device responses.

