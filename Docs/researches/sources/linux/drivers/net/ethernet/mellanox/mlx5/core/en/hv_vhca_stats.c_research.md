# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/hv_vhca_stats.c

## Purpose
Publishes per-ring mlx5e RX/TX counters to the Hyper-V VHCA stats agent. It packages channel counters into a fixed binary buffer and writes them to the Hyper-V VHCA transport on host-controlled intervals.

## Important APIs/Data Structures
`struct mlx5e_hv_vhca_per_ring_stats` contains RX packets/bytes and aggregate TX packets/bytes per channel. The driver uses `priv->stats_agent` fields for the Hyper-V agent pointer, stats buffer, delay, and delayed work item. Public entry points are `mlx5e_hv_vhca_stats_create()` and `mlx5e_hv_vhca_stats_destroy()`.

## Control Flow
Create allocates a buffer sized by `priv->stats_nch`, creates a Hyper-V VHCA stats agent, and initializes delayed work. The agent control callback fills version/ring count, cancels work when command is zero, or schedules periodic/one-shot work according to the command. The work function clears the buffer, copies current channel stats, writes to the Hyper-V agent, and reschedules when a nonzero delay remains. Destroy tears down the agent and frees the buffer.

## Dependencies
Depends on `en.h`, `en/hv_vhca_stats.h`, `lib/hv_vhca.h`, and `lib/hv.h`. It reads `priv->channel_stats`, `priv->max_opened_tc`, `priv->stats_nch`, and `priv->wq`.

## Integration Points
Integrated with the mlx5e private stats-agent member and the Hyper-V VHCA agent framework. It is compiled behind the config gate exposed by the header.

## Risks
The buffer layout is ABI-like between driver and Hyper-V consumer; changing fields or order would break consumers. The work reads stats without taking the main state lock, so it relies on counter storage lifetime being stable while the stats agent is active. Agent creation failure is non-fatal and only logs a warning.

## Test/Build Signals
Build requires `CONFIG_PCI_HYPERV_INTERFACE`. Runtime signals include successful agent creation, Hyper-V control commands, periodic writes, and logged write failures from `mlx5_hv_vhca_agent_write()`.
