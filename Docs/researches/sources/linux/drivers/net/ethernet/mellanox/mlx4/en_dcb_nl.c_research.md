# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/en_dcb_nl.c

## Purpose
This file implements mlx4 Ethernet DCB netlink operations for CEE and IEEE DCBX, including PFC, ETS, max-rate scheduling, QCN parameters/statistics, application priority mapping, and DCBX mode switching.

## Important APIs/Data Structures
The exported integration objects are `mlx4_en_dcbnl_ops` and `mlx4_en_dcbnl_pfc_ops`, both `struct dcbnl_rtnl_ops`. Important local structures model QCN firmware mailboxes: `struct mlx4_congestion_control_mb_prio_802_1_qau_params` and `struct mlx4_congestion_control_mb_prio_802_1_qau_statistics`. The code manipulates `struct ieee_ets`, `struct ieee_pfc`, `struct ieee_maxrate`, `struct ieee_qcn`, `struct dcb_app`, `struct mlx4_en_priv`, and port profile state.

## Control Flow
Capability and state getters read from private DCB/port profile fields. CEE setters update PFC bitmaps and call `mlx4_SET_PORT_general()`. IEEE ETS validation checks priority mapping, TSA support, and ETS bandwidth sum before programming priority-to-TC and scheduler state. PFC programming disables global pause when per-priority pause is enabled. DCBX mode switching resets ETS/PFC or applies CEE state. Max-rate conversion rounds Kbps into hardware units. QCN get/set/stats loop over traffic classes and issue firmware mailbox commands.

## Dependencies
The file depends on `linux/dcbnl.h`, math helpers, `mlx4_en.h`, `fw_qos.h`, command mailboxes from `cmd.c`, and firmware port/QoS commands.

## Integration Points
`mlx4/Makefile` includes this file only when `CONFIG_MLX4_EN_DCB=y`. Netdevice DCBNL registration consumes the ops tables. Firmware integration occurs through `mlx4_SET_PORT_general()`, `mlx4_SET_PORT_PRIO2TC()`, `mlx4_SET_PORT_SCHEDULER()`, and congestion-control command opcodes.

## Risks
DCBX mode validation rejects mixed IEEE and CEE and firmware-managed modes; callers must handle failure return `1` in legacy callbacks. ETS requires bandwidth to sum exactly to 100 when any ETS TC is present. QCN operations depend on firmware capability bits and allocate command mailboxes per operation. PFC changes alter pause behavior and stats bitmap expectations.

## Test/Build Signals
Build should be tested with `CONFIG_MLX4_EN_DCB=y` and `n`. Runtime signals include DCBNL capability reporting, PFC pause programming, ETS validation errors, scheduler programming, max-rate round-trip conversion, QCN unsupported returns without capability, and successful QCN parameter/stat mailbox commands.
