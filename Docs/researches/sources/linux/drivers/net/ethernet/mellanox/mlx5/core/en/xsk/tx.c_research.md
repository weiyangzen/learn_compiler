# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/tx.c

## Purpose

This file implements AF_XDP zero-copy TX for mlx5e. It wakes NAPI for XSK TX work, pulls descriptors from the XSK TX ring, maps them into XDP SQ WQEs, handles TX metadata completion, and posts error-completion NOPs when a descriptor cannot be transmitted.

## Important APIs/Data Structures

- `mlx5e_xsk_wakeup` is the netdev wakeup path used by AF_XDP senders to trigger NAPI on a queue.
- `mlx5e_xsk_tx` consumes XSK TX descriptors up to a budget and emits XDP SQ WQEs through the indirect `sq->xmit_xdp_frame` functions.
- `mlx5e_xsk_tx_post_err` posts a NOP WQE and completion FIFO entries to preserve ordered completions after a failed transmit.
- The code uses `union mlx5e_xdp_info` with `MLX5E_XDP_XMIT_MODE_XSK` and optional `xsk_tx_metadata_compl`.

## Control Flow

Wakeup first verifies XDP is active and the queue id is valid, then marks NAPI missed or posts an async ICOSQ trigger if NAPI is idle. TX loops while budget remains: it checks SQ capacity, peeks an XSK descriptor, obtains DMA address, data pointer, length, and metadata, syncs DMA for device, and invokes the selected XDP frame transmitter. Success pushes XSK completion info into the FIFO; failure completes any open MPWQE session and posts a NOP completion. At the end, any work flushes MPWQE state, rings the doorbell, and releases consumed XSK TX descriptors.

## Dependencies

The file depends on XSK driver APIs, XDP helpers from `en/xdp.h`, pool lookup declarations, mlx5e parameter definitions, NAPI scheduling, async ICOSQ triggering, and the XDP SQ transmit function pointers initialized elsewhere.

## Integration Points

It is called from mlx5e NAPI or XSK TX polling for a dedicated XSK SQ. It integrates with AF_XDP userspace producer rings, XDP SQ completion cleanup, TX metadata operations, and netdev `ndo_xsk_wakeup`.

## Risks

Wakeup must avoid posting NOPs when async ICOSQ is disabled to prevent WQE overrun. TX failures still need ordered completions because AF_XDP does not distinguish successful TX from driver-side errors. Metadata completion storage must stay aligned with FIFO push/pop accounting.

## Test/Build Signals

Runtime signals include successful AF_XDP send, wakeup on `sendto`, no TX progress when XDP is inactive, correct handling of empty TX rings, ordered completions after oversize or failed descriptors, and metadata completion when enabled.
