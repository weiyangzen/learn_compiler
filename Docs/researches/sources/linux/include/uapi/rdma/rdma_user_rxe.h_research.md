# Research: sources/linux/include/uapi/rdma/rdma_user_rxe.h

## Purpose
Defines software RXE provider user ABI structures for address vectors, send/receive work queue elements, DMA/memory metadata, and creation responses.

## Important APIs/Data Structures
- `union rxe_gid`, `struct rxe_global_route`, and `struct rxe_av` describe addressing.
- `struct rxe_send_wr`, `rxe_sge`, `mminfo`, `rxe_dma_info`, `rxe_send_wqe`, and `rxe_recv_wqe` describe software queue entries and memory layout.
- `struct rxe_create_ah_resp`, `rxe_create_cq_resp`, `rxe_resize_cq_resp`, `rxe_create_qp_resp`, `rxe_create_srq_resp`, `rxe_modify_srq_cmd`, and `rxe_queue_buf` define object responses and queue buffers.

## Control Flow
- User space creates RXE resources through uverbs, maps software queues, fills send/receive WQEs, and consumes completions in software-managed buffers.
- Address vectors and global route data are embedded in WQEs to support RXE packet construction over UDP/IP.

## Dependencies
- Includes `<linux/types.h>`, `<linux/socket.h>`, `<linux/in.h>`, and `<linux/in6.h>`.

## Integration Points
- Used by the RXE software RDMA provider and kernel RXE driver.
- Bridges generic RDMA verbs semantics to a software packet implementation with IP socket addressing.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Software queue layouts are shared-memory ABI; producer/consumer indices and element sizes must remain consistent.
- Embedded socket/IP address fields require correct family-specific handling.

## Test/Build Signals
- Build signal is RXE provider/kernel code compiling with shared queue structures.
- Runtime signals are successful RXE device creation, QP/CQ setup, loopback send/receive tests, and correct queue buffer mapping.

