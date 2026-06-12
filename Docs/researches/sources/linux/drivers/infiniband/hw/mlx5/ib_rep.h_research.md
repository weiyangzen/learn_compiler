# Research: sources/linux/drivers/infiniband/hw/mlx5/ib_rep.h

## Purpose

`ib_rep.h` is the small public header for mlx5 RDMA representor support. It exposes representor initialization, cleanup, netdevice lookup, and send-to-vport flow-rule creation to the rest of the mlx5 RDMA driver while hiding the implementation behind `CONFIG_MLX5_ESWITCH`.

## Important APIs and Data Structures

- `extern const struct mlx5_ib_profile raw_eth_profile` lets `ib_rep.c` instantiate representor RDMA devices with the raw Ethernet profile defined in `main.c`.
- `mlx5r_rep_init()` and `mlx5r_rep_cleanup()` register and unregister the representor auxiliary driver.
- `create_flow_rule_vport_sq()` creates a flow rule that sends a raw packet SQ to the represented vport.
- `mlx5_ib_get_rep_netdev()` returns the Ethernet representor netdevice for an eswitch vport.
- When `CONFIG_MLX5_ESWITCH` is disabled, inline stubs return success, `NULL`, or no-op behavior.

## Control Flow

The header itself has no runtime control flow beyond conditional compilation. With eswitch support enabled, calls are resolved to `ib_rep.c`. Without it, module initialization can still call `mlx5r_rep_init()` and `mlx5r_rep_cleanup()` safely, and code paths asking for representor-specific netdevices or flow rules receive `NULL`.

## Dependencies

The header includes `<linux/mlx5/eswitch.h>` for eswitch types and `mlx5_ib.h` for driver-private mlx5 RDMA structures. The non-stub declarations depend on `struct mlx5_ib_dev`, `struct mlx5_ib_sq`, `struct mlx5_eswitch`, `struct mlx5_flow_handle`, and `struct net_device`.

## Integration Points

`main.c` calls `mlx5r_rep_init()` and `mlx5r_rep_cleanup()` during module load and unload. Raw packet transmit setup can call `create_flow_rule_vport_sq()` without directly depending on eswitch internals. `ib_rep.c` uses the `raw_eth_profile` declaration to create representor devices through the common `__mlx5_ib_add()` stage runner.

## Risks

The `CONFIG_MLX5_ESWITCH` stubs intentionally make representor operations disappear. Callers must treat `NULL` flow handles and netdevices as "not applicable" unless they explicitly require representor mode. Because `raw_eth_profile` is declared here but defined in `main.c`, link failures would catch mismatched configuration or symbol visibility issues.

## Test and Build Signals

Build coverage should include both eswitch-enabled and eswitch-disabled configurations. In disabled builds, the module should still initialize with `mlx5r_rep_init()` returning 0. In enabled builds, declarations must match `ib_rep.c`, and consumers should compile without direct inclusion of eswitch implementation details.
