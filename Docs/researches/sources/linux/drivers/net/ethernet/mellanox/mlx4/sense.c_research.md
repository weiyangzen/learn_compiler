# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/sense.c

## Purpose

This file implements automatic mlx4 port-type sensing. It periodically asks firmware whether an auto-configured port should be InfiniBand or Ethernet, compares the sensed result with the current/default configuration, and requests a port type change when needed.

The sensing logic is only started for devices advertising the dual-port dynamic protocol capability flag.

## Important APIs and Data Structures

- `mlx4_SENSE_PORT()`: sends `MLX4_CMD_SENSE_PORT` and decodes firmware output into `enum mlx4_port_type`.
- `mlx4_do_sense_ports()`: fills a per-port sensed type array, falling back to provided defaults when sensing is disabled, not allowed, not configured as auto, or when firmware sensing fails.
- `mlx4_sense_port()`: delayed-work callback that performs a sensing cycle under `port_mutex`, validates candidate parameters, applies changes, and requeues itself.
- `mlx4_start_sense()` and `mlx4_stop_sense()`: lifecycle helpers for scheduling and cancelling the delayed work.
- `mlx4_sense_init()`: initializes `struct mlx4_sense`, enables sensing for all ports, and sets up deferrable work.
- `struct mlx4_sense`: used through `mlx4_priv(dev)->sense`; relevant fields are `dev`, `sense_poll`, `do_sense_port[]`, and `sense_allowed[]`.

## Control Flow

`mlx4_sense_init()` records the owning `mlx4_dev`, marks all ports in `do_sense_port[]`, and binds `sense_poll` to `mlx4_sense_port()`. `mlx4_start_sense()` checks `MLX4_DEV_CAP_FLAG_DPDP` and schedules the delayed work on `mlx4_wq` using `MLX4_SENSE_RANGE`.

Each delayed-work run locks `priv->port_mutex`, calls `mlx4_do_sense_ports()` using the current `dev->caps.port_type[1]` array as defaults, validates the resulting type array with `mlx4_check_port_params()`, and applies it with `mlx4_change_port_types()`. The work is requeued even if validation fails, so sensing continues.

`mlx4_do_sense_ports()` iterates ports from 1 through `dev->caps.num_ports`. It only sends a firmware sense command if per-port sensing is requested and allowed and the port's possible type is `MLX4_PORT_TYPE_AUTO`. If every sensed entry is zero, it leaves the effective configuration at defaults.

`mlx4_stop_sense()` cancels delayed work synchronously, preventing the callback from running after teardown.

## Dependencies

The file depends on the mlx4 command interface (`mlx4_cmd_imm()`), device capability fields under `dev->caps`, the shared mlx4 workqueue `mlx4_wq`, delayed work APIs, and port management helpers in the mlx4 core. It includes `linux/if_ether.h` but does not directly manipulate Ethernet frames.

## Integration Points

This file integrates with mlx4 device initialization and teardown through `mlx4_sense_init()`, `mlx4_start_sense()`, and `mlx4_stop_sense()`. It hands candidate type changes to the broader port management layer via `mlx4_check_port_params()` and `mlx4_change_port_types()`.

The code relies on `port_mutex` to serialize with other port configuration changes. It uses `dev->caps.port_type` and `dev->caps.possible_type` as the shared source of current and allowed port modes.

## Risks

Firmware output is trusted only after a small range check; values greater than 2 are rejected as invalid. If `sense_allowed[]` is not initialized as expected elsewhere, sensing can silently fall back to defaults. Requeueing always occurs after each callback, so missing `mlx4_stop_sense()` during teardown would risk use-after-free.

Because the callback can request real port type changes, lock ordering around `port_mutex` and any command-interface locks matters. The code also assumes port arrays are indexed with ports starting at 1 in capability structures but zero-based in local arrays.

## Test and Build Signals

Build coverage comes from compiling the mlx4 driver. Runtime coverage requires a device or test environment with DPDP-capable ports and auto port type configuration. Useful signals include successful `MLX4_CMD_SENSE_PORT` responses, fallback behavior on command failure, no workqueue activity after `mlx4_stop_sense()`, and correct behavior when `mlx4_check_port_params()` rejects a sensed configuration.
