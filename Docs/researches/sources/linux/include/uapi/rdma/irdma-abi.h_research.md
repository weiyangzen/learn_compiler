# Research: sources/linux/include/uapi/rdma/irdma-abi.h

## Purpose
Defines Intel IRDMA/iWARP/RoCE provider ABI structures for context, PD, CQ, QP, SRQ, AH, memory registration, and modify-QP operations.

## Important APIs/Data Structures
- `IRDMA_ABI_VER` version-tags the provider ABI.
- `enum irdma_memreg_type` and allocation flags define registration and context options.
- `struct irdma_alloc_ucontext_req/resp`, `irdma_alloc_pd_resp`, `irdma_resize_cq_req`, `irdma_create_cq_req/resp`, `irdma_create_srq_req/resp`, `irdma_create_qp_req/resp`, `irdma_mem_reg_req`, `irdma_modify_qp_req/resp`, and `irdma_create_ah_resp` are the core payloads.

## Control Flow
- User space allocates context/PD, creates queues with user-memory addresses, registers memory using provider memory-registration types, and modifies QPs with provider request fields.
- Responses return hardware IDs, mmap offsets, and sizes needed for ring access and doorbells.

## Dependencies
- Includes `<linux/types.h>` and is used as provider data within generic uverbs commands.

## Integration Points
- Used by Intel IRDMA rdma-core provider and the kernel IRDMA driver.
- Supports both iWARP and RoCE style usage through common RDMA objects plus provider details.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- ABI version 5 implies prior compatibility history; additions must preserve old provider behavior.
- Memory-registration type and QP modify fields directly affect DMA and connection state safety.

## Test/Build Signals
- Build signal is matching provider and kernel `IRDMA_ABI_VER` handling.
- Runtime signals include context/CQ/QP creation, MR registration, QP transition, and completion polling on IRDMA hardware.

