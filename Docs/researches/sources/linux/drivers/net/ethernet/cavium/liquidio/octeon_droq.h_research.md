# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_droq.h

## Purpose
`octeon_droq.h` defines the public data model and APIs for LiquidIO Descriptor Ring Output Queues. It describes the hardware descriptor format, per-packet metadata, receive buffer bookkeeping, receive-info dispatch container, per-queue operations, DROQ state, statistics, and exported queue lifecycle/processing functions.

## Important APIs/Data Structures
- `struct octeon_droq_desc` is the hardware descriptor containing packet buffer and info pointers.
- `struct octeon_droq_info` stores firmware-written packet length and `union octeon_rh`.
- `struct octeon_skb_page_info` and `struct octeon_recv_buffer` track DMA-mapped pages and virtual receive buffers associated with descriptors.
- `struct oct_droq_stats` records queue, RX, drop, VXLAN, and allocation-failure counters.
- `struct octeon_recv_pkt` and `struct octeon_recv_info` package slow-path receive data for dispatch callbacks.
- `octeon_alloc_recv_info()` and `octeon_free_recv_info()` allocate/free the receive-info plus embedded packet record.
- `octeon_dispatch_fn_t` defines opcode dispatch callback shape.
- `struct octeon_droq_ops` defines fast-path raw packet callbacks, NAPI callback, poll mode, and drop-on-max policy.
- `struct octeon_droq` stores ring indices, descriptor memory, buffer list, hardware registers, stats, NAPI state, and dispatch list.
- Public functions include DROQ init/delete/create, ops register/unregister, dispatch registration helpers, hardware packet checking, process/poll entry points, IRQ enable, and refill retry.

## Control Flow
The header has inline allocation flow in `octeon_alloc_recv_info()`: it allocates one block containing `struct octeon_recv_info`, `struct octeon_recv_pkt`, and optional reserved bytes, then points `recv_pkt` and `rsvd` into the block. All other control flow is implemented in `octeon_droq.c`.

## Dependencies
- Requires `union octeon_rh` and related ABI constants from `liquidio_common.h`.
- Uses Linux DMA, page, SKB, list, NAPI, atomic, and `call_single_data_t` types through includers.
- References `struct octeon_device` from `octeon_device.h`.

## Integration Points
- Included by device setup, VF main, representor, console-adjacent code, and any module that registers receive dispatch or DROQ ops.
- `octeon_recv_info` is the common handoff object for slow-path firmware messages such as link updates and VF representor packets.
- `octeon_droq_ops` is the fast-path bridge from queue processing to NIC packet delivery.

## Risks
- `struct octeon_droq` contains duplicate `read_idx` declarations in this source snapshot; users compile with the exact header and any cleanup must be verified against build behavior.
- `MAX_RECV_BUFS` assumes 64 KiB maximum packets and 1 KiB-class buffers; changing buffer sizes or firmware max packet size requires recalculating this bound.
- `octeon_alloc_recv_info()` uses `GFP_ATOMIC`, so large `extra_bytes` values can fail in interrupt context.
- Ring index and counter fields are shared with interrupt/NAPI processing and must be updated consistently by implementation code.

## Test/Build Signals
- Build all users of `octeon_droq.h`, especially `octeon_droq.c`, VF main, and representor code.
- Runtime tests should validate receive-info allocation/free, DROQ ops registration, dispatch callback delivery, ring refill, and NAPI polling.
