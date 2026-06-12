# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/pool.h

## Purpose

This header exposes the small AF_XDP pool interface used by mlx5e XSK setup and data paths. It provides safe per-channel pool lookup and declares the netdev setup callback and parameter builder implemented in `pool.c`.

## Important APIs/Data Structures

- `mlx5e_xsk_get_pool` returns the `xsk_buff_pool` for a queue index after checking that `struct mlx5e_xsk` and its pool array exist and that the index is within `params->num_channels`.
- `mlx5e_build_xsk_param` fills `struct mlx5e_xsk_param` from a bound pool.
- `mlx5e_xsk_setup_pool` is declared as the `.ndo_bpf` callback for XSK pool binding and unbinding.

## Control Flow

The inline lookup is intentionally defensive: missing XSK state, missing pool array, or out-of-range queue index all produce `NULL`. Callers use `NULL` both as "no pool installed" and as validation failure, while `pool.c` performs the higher-level state transitions for setup and teardown.

## Dependencies

The header depends on mlx5e core definitions from `en.h`, including `struct mlx5e_params`, `struct mlx5e_xsk`, and the channel count. It forward-declares `struct mlx5e_xsk_param` and uses the kernel `struct xsk_buff_pool` type through included mlx5e headers.

## Integration Points

Queue setup code, wakeup paths, and channel open code use this header to determine whether a channel should have XSK-specific queues. The setup callback is exported to the netdevice BPF/XDP configuration path.

## Risks

Because `NULL` does not distinguish absent state from invalid index, callers that need user-visible errors must validate queue IDs separately. Pool array lifetime is refcounted in `pool.c`, so data-path consumers must only use this helper under the driver state guarantees that keep the array alive.

## Test/Build Signals

Compilation validates that mlx5e XSK structures are visible. Runtime signals are indirect: XSK bind should see an empty slot, duplicate bind should detect an existing pool, and out-of-range queue IDs should be rejected before dereferencing the pool array.
