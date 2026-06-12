# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/fw.h

## Purpose

`fw.h` is the local firmware-command interface header for mlx4 core code. It defines the data structures filled from firmware mailboxes and declares command helper APIs implemented mainly in `fw.c` and consumed by initialization, EQ, ICM, port, and virtualization code.

## Important APIs/Data Structures

- `struct mlx4_dev_cap` captures device-wide resource limits, reserved resources, table entry sizes, feature flags, BlueFlame attributes, RSS/flow-steering limits, QoS/rate-limit caps, health buffer address, per-port capabilities, WoL flags, and user-clock mapping support.
- `struct mlx4_port_cap` captures per-port link/type/MTU/VL/GID/PKEY/MAC/VLAN/transceiver/DMFS details.
- `struct mlx4_func_cap` and `struct mlx4_func` describe PF/VF capabilities, quotas, EQ limits, reserved lkey, special QPs, physical port mapping, and PCI function metadata.
- `struct mlx4_init_hca_param`, `struct mlx4_init_ib_param`, and `struct mlx4_set_ib_param` hold HCA and IB-port initialization/query parameters.
- Public command prototypes include QUERY/INIT/CLOSE, MAP/UNMAP firmware areas, ICM sizing, MOD_STAT_CFG, NOP, and SR-IOV wrappers such as `mlx4_QUERY_FUNC_CAP_wrapper()`.

## Control Flow

This header has no executable control flow. It establishes the type contract used by command parsing and setup code. Firmware query functions populate these structures; later initialization and subsystem code reads them to size resources, select port behavior, configure EQ/CQ sizes, and gate optional offloads.

## Dependencies

The header includes `mlx4.h` for core device definitions and `icm.h` for ICM mapping parameters. It depends on mlx4 public device types such as `struct mlx4_rate_limit_caps`, constants such as `MLX4_MAX_PORTS`, and command wrapper types such as `struct mlx4_vhcr` and `struct mlx4_cmd_mailbox`.

## Integration Points

- `fw.c` implements most declared functions and fills the structures.
- `eq.c` uses firmware query/NOP helpers for event handling and interrupt tests.
- `icm.c` depends on ICM mapping declarations and firmware map commands.
- Ethernet, RDMA, and auxiliary driver paths consume `struct mlx4_dev_cap` and `struct mlx4_port_cap` through `dev->caps`.
- SR-IOV master/slave command handling uses the wrapper prototypes to virtualize firmware responses.

## Risks

- Structure fields mirror firmware semantics but are plain C fields, so readers must know whether values are raw firmware exponents, decoded counts, flags, or per-port arrays.
- Per-port arrays are indexed from 1 through `MLX4_MAX_PORTS`, making index 0 intentionally unused in many call sites.
- Adding or changing fields requires synchronized parsing in `fw.c` and consumers in resource sizing or feature gating.
- Header coupling is broad; changes can rebuild much of mlx4 core and Ethernet/RDMA integration.

## Test/Build Signals

The main signal is compile coverage across mlx4 core, Ethernet, RDMA, SR-IOV, and QoS configurations. Runtime validation comes indirectly from successful firmware probe, HCA initialization, EQ/ICM setup, and feature gating based on populated `dev->caps` and per-port capability arrays.
