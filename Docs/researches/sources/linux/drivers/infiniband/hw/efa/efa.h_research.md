# Research: sources/linux/drivers/infiniband/hw/efa/efa.h

## Purpose
`efa.h` is the top-level internal header for the EFA RDMA driver. It defines the driver object model, per-object RDMA wrappers, interrupt bookkeeping, counters, and verbs function prototypes exported across EFA source files.

## Important APIs/Data Structures
- `struct efa_dev` embeds `struct ib_device` and `struct efa_com_dev`, tracks PCI BAR ranges, IRQ vectors, admin IRQ, stats, completion EQs, and an xarray of interrupt-enabled CQs.
- `struct efa_irq` describes MSI-X handlers, vector indices, affinity hints, and names.
- `struct efa_stats` contains atomic64 driver error and keepalive counters.
- RDMA object wrappers include `efa_ucontext`, `efa_pd`, `efa_mr`, `efa_cq`, `efa_qp`, `efa_ah`, and `efa_eq`.
- Function prototypes cover query, PD, QP, CQ, MR, ucontext, mmap, AH, modify QP, link layer, and hardware stats operations.

## Control Flow
The header has no executable flow. It establishes the structures passed between probe/main code, communication code, and verbs implementations. Verbs callbacks allocate/fill the wrapper structs and use `efa_com_*` command helpers through the embedded `edev`.

## Dependencies
It depends on Linux PCI/interrupt/bitops headers, RDMA ABI and verbs headers, and `efa_com_cmd.h`. Several declarations reference types from RDMA core such as `ib_dmah`, `uverbs_attr_bundle`, `rdma_user_mmap_entry`, and `rdma_hw_stats`.

## Integration Points
`efa_dev.ibdev` is the RDMA core integration object, while `efa_dev.edev` is the low-level admin/MMIO communication object implemented in `efa_com.c`. The wrapper structs are used by `efa_verbs.c` and `efa_main.c` objects listed in the Makefile. CQ interrupt routing integrates `efa_eq`, `efa_irq`, and `cqs_xa`.

## Risks
These structures are shared across multiple objects, so field changes affect allocation, teardown, mmap, and admin command paths. Atomic stats are explicitly required to remain atomic64-only. Mmap entry pointers in QP/CQ structs require careful lifetime management with RDMA core mmap cleanup. CQ xarray stores only interrupt-enabled CQs, so code must handle polling CQs separately.

## Test/Build Signals
Build coverage comes from all EFA objects including this header. Runtime signals include successful probe, IRQ allocation, ucontext/PD/QP/CQ/MR/AH lifecycle tests, mmap cleanup, hardware stats reads, and interrupt CQ dispatch through EQs.
