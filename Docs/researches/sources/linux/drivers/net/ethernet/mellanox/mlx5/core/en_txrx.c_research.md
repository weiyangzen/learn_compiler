# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_txrx.c

## Purpose
This file coordinates mlx5e per-channel NAPI polling across TX completions, RX completions, XDP, AF_XDP, internal control SQs, kTLS RX resync work, DIM interrupt moderation, CQ arming, and forced interrupt triggering.

## Important APIs/Data Structures
- `mlx5e_napi_poll` is the channel NAPI poll function.
- `mlx5e_trigger_irq` posts a NOP WQE on an internal control SQ and rings the doorbell to force an interrupt/NAPI wakeup.
- `mlx5e_handle_tx_dim` and `mlx5e_handle_rx_dim` sample CQ events, packets, and bytes for `net_dim`.
- `mlx5e_napi_xsk_post` coordinates AF_XDP TX polling, RX refill, and need-wakeup flags.
- Channel state used here includes regular TX SQs, optional QoS SQs behind RCU, RX RQ, XDP SQs, XSK RQ/SQ, ICOSQ/AICOSQ, NAPI stats, and affinity masks.

## Control Flow
`mlx5e_napi_poll` enters under RCU read lock, polls all regular TX CQs, then any RCU-published QoS TX CQs. If `budget` is zero, it skips RX and refill work because it may be running in IRQ context.

For normal budgets it polls XDP completion queues, AF_XDP RX first when open, then regular RX for remaining budget. It polls internal control SQ completions, clears pending XSK TX state only when async ICOSQ completions were actually consumed, handles pending kTLS RX resync work, refills regular RX WQEs, polls XSK TX completions, posts AF_XDP TX/RX work, and decides whether polling is still busy.

If busy and the CPU still matches channel affinity, it consumes the full budget to keep NAPI scheduled. If affinity changed, it tries to complete NAPI with a reduced work count, arms TX/RX/control CQs, updates DIM samples, and triggers an async ICOSQ interrupt when AF_XDP work could otherwise be stranded.

## Dependencies
The file depends on Linux NAPI, IRQ affinity, RCU, AF_XDP need-wakeup APIs, mlx5e TX/RX/XDP/XSK helpers, CQ arm/poll helpers, DIM, and kTLS RX resync support.

## Integration Points
- Channel open code registers `mlx5e_napi_poll` as the NAPI callback.
- `en_tx.c`, RX code, XDP code, and XSK modules provide the CQ poll and refill routines invoked here.
- IRQ handlers schedule the channel NAPI instance, and CQ arming here controls future interrupt delivery.
- QoS queues are dynamically exposed through `c->qos_sqs` under RCU.

## Risks
- `budget == 0` must not run RX/refill work; violating this can break IRQ-context assumptions.
- AF_XDP need-wakeup ordering is race-sensitive with userspace, so flags are set before refill/TX and cleared only after queue state changes.
- CQ arming after `napi_complete_done` must happen after all relevant polling/refill work to avoid missed interrupts.
- Affinity-change handling deliberately forces full budget or async interrupts in specific cases; mistakes can cause latency spikes or stuck XSK traffic.

## Test/Build Signals
Build requires mlx5e Ethernet support, with optional XDP, AF_XDP, and kTLS coverage. Runtime signals include sustained RX/TX under NAPI, QoS queue traffic, XDP redirect/drop traffic, AF_XDP need-wakeup applications, CPU affinity changes, and expected DIM updates without missed completions.
