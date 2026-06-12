# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_rx.c

## Purpose

This file implements mlx5e kTLS RX offload. It creates RX TLS contexts, installs accelerated TCP steering rules, posts ICOSQ WQEs for static/progress parameters and PSV queries, handles resync requests and completions, updates TLS record sequence numbers from received SKBs, and removes RX offload contexts.

## Important APIs/Data Structures

- `struct mlx5e_ktls_offload_context_rx` stores RX TLS context state, rule handle, DEK, TIR, resync state, and reference count.
- `struct accel_rule` defers flow-rule installation/removal work.
- `struct mlx5e_ktls_rx_resync_ctx` and `struct mlx5e_ktls_rx_resync_buf` manage PSV query and progress parameter writes.
- `mlx5e_ktls_add_rx` and `mlx5e_ktls_del_rx` are the TLS RX context lifecycle entry points.
- `mlx5e_ktls_rx_resync`, `mlx5e_ktls_handle_rx_skb`, `mlx5e_ktls_handle_get_psv_completion`, `mlx5e_ktls_handle_ctx_completion`, and `mlx5e_ktls_rx_handle_resync_list` implement runtime resync and completion handling.

## Control Flow

Add RX selects an RX queue for the socket, creates a key, allocates private RX context, initializes resync state, posts context parameter WQEs, and schedules flow-rule work so matching TCP traffic reaches the TLS TIR. On RX packets, the data path updates sequence tracking and can queue resync work when hardware asks for it. Resync posts a PSV query through ICOSQ, completion compares hardware and software sequence state, and a match can post progress parameter updates. Delete removes flow rules, waits for context completion, drops references, destroys keys, and increments deletion stats.

## Dependencies

The file depends on mlx5e kTLS declarations, TCP acceleration flow steering, TLS socket context APIs, ICOSQ WQE posting, PSV WQE formats, workqueues, socket reference handling, and RX queue/channel state.

## Integration Points

`ktls.c` dispatches TLS RX add/delete/resync operations here. `fs_tcp.c` supplies per-socket steering. mlx5e ICOSQ completion code calls the context and PSV completion handlers. RX NAPI calls `mlx5e_ktls_handle_rx_skb` and channel polling drains resync lists.

## Risks

RX resync is concurrency-heavy: socket lifetime, context references, workqueue callbacks, ICOSQ completions, and TLS core callbacks must line up. Flow-rule work can race with context deletion if references are mishandled. WQE size limits are checked at capability time, but posting still depends on channel ICOSQ availability. Sequence-number comparison must handle IPv4/IPv6 sockets and retransmission/resync timing.

## Test/Build Signals

Runtime signals include successful RX TLS context add, TCP steering rule installation, TLS RX packets marked offloaded, resync requests completing, PSV completions updating progress parameters, context deletion stats increasing, and no leaked keys or rules after socket close.
