# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/pool.c

## Purpose

This file implements AF_XDP buffer-pool attachment and detachment for mlx5e channels. It validates XSK pool geometry, DMA maps the user UMEM pool, stores the pool per channel, and opens or closes XSK-specific RX/TX queue objects when the netdevice is already opened with an XDP program.

## Important APIs/Data Structures

- `mlx5e_xsk_setup_pool` is the `.ndo_bpf` entry point for binding or unbinding an `xsk_buff_pool` to a queue id.
- `mlx5e_build_xsk_param` derives `struct mlx5e_xsk_param` fields from `xsk_buff_pool` headroom, chunk size, and unaligned mode.
- `mlx5e_xsk_get_pools`, `mlx5e_xsk_put_pools`, `mlx5e_xsk_add_pool`, and `mlx5e_xsk_remove_pool` manage the per-channel pool array and reference count in `struct mlx5e_xsk`.
- `mlx5e_xsk_map_pool` and `mlx5e_xsk_unmap_pool` wrap XSK DMA mapping with `DMA_ATTR_SKIP_CPU_SYNC`.

## Control Flow

Enablement validates that no pool is already installed for the channel, rejects oversized headroom or chunk sizes, allocates channel parameters, maps UMEM DMA, records the pool, and builds XSK channel parameters. If the device is closed or has no XDP program, it only validates the future queue configuration. If open and XDP-active, it opens XSK queues, activates them, updates RX resources to steer to XSK, then deactivates the regular RQ. Disablement reverses this by reactivating the regular RQ, waiting for RX WQEs, updating RX resources back, deactivating and closing XSK queues, removing the pool, and unmapping DMA.

## Dependencies

It depends on `<net/xdp_sock_drv.h>` for XSK pool APIs, `setup.h` for queue open/close helpers, and `en/params.h` for channel parameter construction and validation. It also relies on mlx5 core DMA device lookup and the mlx5e channel state protected by `priv->state_lock`.

## Integration Points

The file integrates with netdev AF_XDP setup, mlx5e channel lifecycle, RX resource steering, NAPI triggering, ICOSQ wakeups, and XDP program state. It coordinates with `setup.c` to create XSK RQ/SQ objects and with `pool.h` consumers to look up the active pool by channel index.

## Risks

Enable and disable paths must unwind in exact reverse order to avoid mapped UMEM without a pool entry or live XSK queues without steering. The open-but-no-XDP path deliberately delays object creation, so later channel reopen and XDP program installation must honor the stored pool. The code also warns on striding RQ oversized UMR mode because some XSK frame sizes can work but with poor performance.

## Test/Build Signals

Build requires AF_XDP driver APIs and mlx5e XDP support. Runtime signals include successful `XDP_SETUP_XSK_POOL`, expected `-EBUSY` for duplicate bind, `-EINVAL` for invalid queue or pool geometry, RX resource switching on open devices, and clean DMA unmap on pool removal.
