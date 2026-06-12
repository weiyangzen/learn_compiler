# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/mlx5_core.h

## Purpose
This is the central internal mlx5 core header. It declares logging helpers, shared firmware command attributes, capability/lifecycle APIs, port and devlink helper APIs, feature probes, and many cross-subsystem entry points used throughout the driver.

## Important APIs/Data Structures
Important macros include `mlx5_core_dbg`, `mlx5_core_err`, `mlx5_core_warn`, rate-limited variants, `mlx5_log`, `ACCESS_KEY_LEN`, `FT_ID_FT_TYPE_OFFSET`, `MLX5_DEFAULT_PROF`, `MLX5_SF_PROF`, and `MLX5_FLEXIBLE_INLEN`. The header defines `struct mlx5_cmd_allow_other_vhca_access_attr`, `struct mlx5_cmd_alias_obj_create_attr`, `struct mlx5_port_eth_proto`, `struct mlx5_module_eeprom_query_params`, and `struct mlx5_link_info`.

It declares core lifecycle, command, health, SR-IOV, QoS, port, firmware flashing, devlink, flow steering, SF, ECPF, event, and alias-object APIs. Inline helpers identify SF core devices, convert SF core devices to auxiliary devices, compute EC VF vport/function ids, compute max EQ capability, and gate PCIe congestion events.

## Control Flow
This header does not implement the main lifecycle but defines the callable stages used by `main.c`: command init/enable/disable, HCA init/teardown, events, attach/register/unregister, init/load/unload variants, and recovery. Inline helpers add small control decisions such as capability fallback for max EQs or compile-time stubs for TPH steering tag support.

## Dependencies
It includes Linux core, firmware, CQ, flow steering, mlx5 driver, and local devcom headers. It depends on many mlx5 capability macros and on `struct mlx5_core_dev` from the public mlx5 driver header.

## Integration Points
Most source files in this group include `mlx5_core.h` for logging, core device lifecycle declarations, capability access, and command helper declarations. Socket-Direct uses alias-object attributes and shared access-key constants. PCI VSC uses semaphore constants. Main lifecycle code implements many declarations from this header.

## Risks
Because this header is widely included, changes can trigger broad rebuilds and subtle ABI shifts. Logging macros assume a valid `dev->device`. `MLX5_FLEXIBLE_INLEN` prevents integer overflow in command buffer sizing, so bypassing it in new flexible-input commands can reintroduce overflow risks. Inline capability helpers encode policy, such as disabling PCIe congestion events for Socket-Direct devices.

## Test/Build Signals
Build signal is broad: any prototype or inline mismatch appears across mlx5 core, Ethernet, RDMA, SF, and devlink code. Focused tests should cover flexible input length overflow detection, SF and EC VF helper calculations, max EQ fallback, and alias-object command users.
