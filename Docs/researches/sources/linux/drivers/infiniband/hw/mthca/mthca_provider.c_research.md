# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_provider.c

## Purpose
This file is the MTHCA RDMA core provider implementation. It exposes device, port, PD, CQ, QP, SRQ, AH, MR, mmap, multicast, and MAD operations through `struct ib_device_ops`.

## Important APIs and Data Structures
Major callbacks include `mthca_query_device()`, `mthca_query_port()`, `mthca_alloc_ucontext()`, `mthca_alloc_pd()`, `mthca_create_qp()`, `mthca_create_cq()`, `mthca_reg_user_mr()`, and `mthca_register_device()`. It uses uverbs ABI command/response structs, `struct mthca_ucontext`, `struct mthca_pd`, `struct mthca_qp`, `struct mthca_cq`, `struct mthca_srq`, and `struct mthca_mr`.

## Control Flow
Query paths issue management MADs through `mthca_MAD_IFC()` and decode attributes. Ucontext allocation allocates a UAR, optional user doorbell table, and returns QP/UARC sizing to userspace. Create paths validate udata, map user doorbell pages, call resource allocators, and copy object numbers back. MR registration pins user memory, writes MTT chunks, and creates an MPT. Registration initializes node data, installs base ops, optional SRQ ops, and Tavor vs Arbel post/arm ops before calling `ib_register_device()`.

## Dependencies
The file depends on RDMA core headers, uverbs ABI, MAD helpers, `mthca_cmd.h`, `mthca_memfree.h`, and many MTHCA resource functions declared elsewhere in the driver.

## Integration Points
This is the primary bridge between RDMA core and the hardware-specific files in this group. It wires multicast to `mthca_mcg.c`, PD/MR to `mthca_pd.c` and `mthca_mr.c`, QP/SRQ to their alloc/post handlers, and mem-free doorbells to `mthca_memfree.c`.

## Risks
Error unwinds must unmap doorbells, free firmware objects, and release user memory exactly once. Uverbs ABI validation must match userspace libmthca expectations. Device-variant ops must be selected consistently with `mthca_is_memfree()` and SRQ capability flags.

## Test and Build Signals
Build signals include successful RDMA provider registration. Runtime signals include `ibv_devinfo`, PD/CQ/QP/MR create-destroy, user mmap of UAR, CQ resize, MAD queries, multicast attach/detach, and clean unregister without catas polling leaks.
