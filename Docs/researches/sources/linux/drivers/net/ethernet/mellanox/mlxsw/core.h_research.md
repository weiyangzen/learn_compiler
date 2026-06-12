# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core.h

## Purpose

This header is the public in-driver contract for the `mlxsw` core. It declares the opaque core and port types, bus and model-driver interfaces, register/packet/trap APIs, devlink and resource helpers, workqueue helpers, config profiles, optional hwmon/thermal hooks, SKB control-block layout, and line-card integration structures.

## Important APIs/Data Structures

- `struct mlxsw_driver` describes a model driver: `kind`, private size, firmware requirements, config profile, init/fini, port split/unsplit, selected devlink shared-buffer and trap callbacks, resource registration, KVD sizing, PTP TX notification, and CQE capability.
- `struct mlxsw_bus` describes a transport implementation with bus init/fini, SKB TX, command execution, clock reads, LAG/flood mode queries, and feature flags `MLXSW_BUS_F_TXRX` and `MLXSW_BUS_F_RESET`.
- `struct mlxsw_bus_info` carries the discovered device kind/name, `struct device`, firmware revision, VSD/PSID, and clock capability flags.
- `struct mlxsw_config_profile` is the large firmware configuration contract used during bus initialization. Its `used_*` bits describe which fields are valid.
- `struct mlxsw_listener`, `struct mlxsw_rx_listener`, and `struct mlxsw_event_listener` describe trap-backed packet and event callbacks; macros such as `MLXSW_RXL()` and `MLXSW_EVENTL()` build common listener initializers.
- `struct mlxsw_tx_info`, `struct mlxsw_txhdr_info`, `struct mlxsw_rx_info`, `struct mlxsw_rx_md_info`, and `struct mlxsw_skb_cb` define SKB metadata exchanged between bus/core/model layers.
- `struct mlxsw_linecard`, `struct mlxsw_linecards`, and `struct mlxsw_linecards_event_ops` expose core line-card state and active/inactive event callbacks.

## Control Flow

- Bus drivers discover hardware, fill `mlxsw_bus_info`, and call `mlxsw_core_bus_device_register()` with a `struct mlxsw_bus`. The core uses `device_kind` to find a matching `struct mlxsw_driver`.
- Model drivers register and unregister themselves through `mlxsw_core_driver_register()` and `mlxsw_core_driver_unregister()`.
- During initialization, the core invokes bus callbacks, then optional model callbacks, and other subsystems interact through this header's helpers rather than reaching into `struct mlxsw_core`.
- Register access callers use `mlxsw_reg_query()` / `mlxsw_reg_write()` for synchronous operations or `mlxsw_reg_trans_*()` for EMAD bulk operations.
- Packet consumers register listeners or traps, while transmitters call SKB TX helpers and use `mlxsw_skb_cb()` for private metadata layout in `skb->cb`.
- Port-owning drivers create devlink ports with `mlxsw_core_port_init()` or `mlxsw_core_cpu_port_init()`, link netdevices through `mlxsw_core_port_netdev_link()`, and later tear them down with matching fini calls.

## Dependencies

- Kernel headers: module, device, slab/gfp, types, skbuff, workqueue, network namespace, auxiliary bus, and devlink.
- Local contracts: `trap.h`, `reg.h`, `cmd.h`, `resources.h`, and MLX firmware flashing definitions from `../mlxfw/mlxfw.h`.
- Optional build-time dependencies are guarded by `CONFIG_MLXSW_CORE_HWMON` and `CONFIG_MLXSW_CORE_THERMAL`; disabled builds get inline no-op init/fini shims.

## Integration Points

- `core.c` implements most prototypes in this header and owns the hidden layout of `struct mlxsw_core` and `struct mlxsw_core_port`.
- Spectrum/minimal model drivers consume `struct mlxsw_driver`, config profiles, trap macros, port APIs, and resource helpers.
- PCI/I2C bus drivers implement `struct mlxsw_bus` and rely on the command/SKB/clock callback signatures.
- Environment, thermal, hwmon, and line-card modules are wired through the exported init/fini and event-operation prototypes.
- devlink-facing code uses `mlxsw_core_net()`, resource IDs, devlink port getters, and trap/group/policer callbacks.

## Risks

- The header is a broad internal ABI. Changing callback signatures or struct fields can cascade across all mlxsw bus, model, environment, and line-card code.
- `struct mlxsw_skb_cb` must fit in `skb->cb`; the inline `BUILD_BUG_ON` catches size growth only at compile time.
- The `used_*` bitmap style in `struct mlxsw_config_profile` requires callers to set validity flags consistently with payload values.
- Listener macros encode trap IDs, actions, trap groups, and control/event state. Incorrect macro arguments can program firmware traps incorrectly while still compiling.
- Line-card slot indexing uses one-based slot numbers in `mlxsw_linecard_get()`, so zero and off-by-one mistakes are easy at integration boundaries.

## Test/Build Signals

- Build signal: all consumers compile against the callback and struct definitions, including builds with and without hwmon/thermal configs.
- Static signal: `BUILD_BUG_ON(sizeof(mlxsw_skb_cb) > sizeof(skb->cb))` verifies SKB control-block compatibility.
- Runtime signal: successful bus-device registration validates the `mlxsw_bus` and `mlxsw_driver` contracts together.
- devlink/ethtool signal: port creation, traps, resources, line-card events, and clock/PTP consumers exercise separate sections of this header.
