# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp/client.h

## Purpose
Declares the ISHTP client abstraction, client ring defaults, DMA transfer policy constants, and internal client/buffer/DMA APIs shared by ISHTP client, HBM, and buffer code.

## Important APIs/data structures
Defines `CL_DEF_*`, `CL_MAX_*`, `DMA_SLOT_SIZE`, `DMA_WORTH_THRESHOLD`, and transfer path constants. `struct ishtp_cl_tx_ring` wraps TX list nodes and message buffers. `struct ishtp_cl` is the central per-client state structure, carrying bus linkage, IDs, flow-control counters, DMA ack state, RX/TX rings, wait queue, stats, timestamps, and opaque `client_data`. Declares client lookup, send, receive, ring allocation, DMA, and request-block helper APIs. Provides inline `ishtp_cl_cmp_id()`.

## Control flow
The header does not execute logic, but it shapes the client lifecycle: callers allocate/link/connect a client, maintain RX/TX ring pools, send HBM flow control, and route IPC/DMA completions through the declared functions.

## Dependencies
Includes Linux types and `ishtp-dev.h`. It relies on `struct ishtp_cl_device`, `struct ishtp_device`, `struct ishtp_msg_hdr`, `struct dma_xfer_hbm`, and request-buffer types supplied by adjacent ISHTP headers.

## Integration points
Included by `client.c`, `hbm.c`, `dma-if.c`, buffer code, and client drivers using exported ISHTP client APIs. The DMA declarations connect client TX/RX logic with HBM DMA transfer messages.

## Risks
`struct ishtp_cl` exposes many mutable fields to local implementation files, so state invariants depend on convention rather than encapsulation. Ring sizes are externally settable and must remain within allocator assumptions. Ack flags and flow-control counters are small integer fields used across asynchronous paths.

## Test/build signals
A build catches structure/API drift across ISHTP implementation files. Runtime validation is indirect: clients must connect, send, receive, and recycle buffers without leaking IDs, ring entries, or DMA slots.
