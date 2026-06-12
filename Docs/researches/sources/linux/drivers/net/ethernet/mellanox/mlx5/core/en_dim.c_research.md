# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_dim.c

## Purpose
`en_dim.c` implements mlx5e dynamic interrupt moderation enable/disable and workqueue callbacks for RX and TX completion queues. It applies DIM-selected moderation profiles to mlx5 CQs.

## Important APIs/Data Structures
- `mlx5e_rx_dim_work()` and `mlx5e_tx_dim_work()` are DIM work callbacks for RX RQs and TX SQs.
- `mlx5e_dim_rx_change()` enables or disables DIM on an RX queue.
- `mlx5e_dim_tx_change()` enables or disables DIM on a TX queue.
- Internal `mlx5e_dim_enable()` allocates `struct dim`, initializes its work, sets mode/private queue pointer, and programs CQ period mode.
- Internal `mlx5e_complete_dim_work()` applies `struct dim_cq_moder` to a CQ and restarts measurement.

## Control Flow
Enabling DIM allocates a `struct dim` on the queue CPU's NUMA node, initializes the work callback, records the CQ period mode and queue pointer, modifies the CQ period mode in hardware, stores the DIM pointer on the queue, and sets the queue DIM state bit. Disabling clears the state bit, waits for network readers with `synchronize_net()`, cancels pending DIM work, frees the DIM object, and clears the queue pointer. Work callbacks fetch RX or TX moderation profile values from net DIM and apply CQ moderation.

## Dependencies
The file depends on `en.h`, `en/dim.h`, Linux net DIM profile helpers, mlx5 CQ moderation APIs, queue state bits, and workqueue/cancel primitives.

## Integration Points
Channel configuration code toggles RX/TX DIM through `mlx5e_dim_rx_change()` and `mlx5e_dim_tx_change()`. NAPI/CQ paths schedule DIM work through the `struct dim` stored on RQ/SQ. Hardware CQ moderation changes go through mlx5 core CQ commands.

## Risks
Disabling must clear the state bit before freeing so datapath code stops scheduling work. `synchronize_net()` and `cancel_work_sync()` are required to avoid use-after-free. If period-mode programming fails during enable, the DIM object is freed and the queue remains unchanged. RX and TX use different profile helpers and queue pointers, so mixing them would program wrong moderation.

## Test/Build Signals
Build signals include net DIM and mlx5 CQ moderation APIs. Runtime signals include successful toggling of adaptive moderation, CQ moderation changes following DIM profile indices, no pending work after queue teardown, and stable behavior when enable is called repeatedly with the current state.
