# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/fw_qos.c

## Purpose

`fw_qos.c` implements firmware command helpers for enhanced QoS. It configures priority-to-traffic-class mappings, ETS scheduler/rate limits, VPP allocation per user priority, and per-vport QoS parameters.

## Important APIs/Data Structures

- `mlx4_SET_PORT_PRIO2TC()` packs eight user priorities into four nibbled bytes and sends `MLX4_CMD_SET_PORT` with the `MLX4_SET_PORT_PRIO2TC` modifier.
- `mlx4_SET_PORT_SCHEDULER()` fills eight traffic-class scheduler records with priority group, bandwidth percentage, and optional max bandwidth unit/value.
- `mlx4_ALLOCATE_VPP_get()` and `mlx4_ALLOCATE_VPP_set()` query or set VPP distribution across priorities using `MLX4_CMD_ALLOCATE_VPP`.
- `mlx4_SET_VPORT_QOS_get()` and `mlx4_SET_VPORT_QOS_set()` query or set per-priority QoS for a vport using `MLX4_CMD_SET_VPORT_QOS`.
- Local mailbox structures include `mlx4_set_port_prio2tc_context`, `mlx4_set_port_scheduler_context`, `mlx4_alloc_vpp_param`, `mlx4_prio_qos_param`, and `mlx4_set_vport_context`.

## Control Flow

Each helper allocates a command mailbox, treats `mailbox->buf` as the relevant firmware context, encodes caller-provided arrays into firmware-endian fields, invokes `mlx4_cmd()` or `mlx4_cmd_box()`, and frees the mailbox before returning the firmware/core error code.

Scheduler setup chooses 100 Mbps units when `ratelimit[i]` fits the firmware 100M-unit range; otherwise it divides by 10 and uses 1 Gbps units. Missing or zero rate limits are encoded as the default value with 1 Gbps units.

VPP query reads the total available VPP count and per-priority distribution from big-endian mailbox fields. VPP set writes the requested per-priority distribution. Vport QoS query converts firmware `bw_share`, `max_avg_bw`, and low-bit enable status into `struct mlx4_vport_qos_param`; set writes share, max bandwidth, and enable shifted into the firmware enable bit.

## Dependencies

This file depends on `fw_qos.h` for constants and public prototypes, `fw.h` for command/mailbox infrastructure, and mlx4 command opcodes from `<linux/mlx4/cmd.h>`. It uses endian conversion helpers and firmware constants such as `MLX4_SET_PORT_*`, `MLX4_CMD_ALLOCATE_VPP`, `MLX4_CMD_SET_VPORT_QOS`, and rate-limit unit constants.

## Integration Points

- Higher-level Ethernet or admin QoS configuration code calls these exported helpers after capability discovery indicates ETS/VPP/vport QoS support.
- `fw.c` parses related capability bits such as ETS configuration and granular QoS per VF.
- Firmware command execution is shared with the rest of mlx4 core through the command mailbox allocator and `mlx4_cmd()`/`mlx4_cmd_box()`.

## Risks

- Input arrays are assumed to contain eight valid entries; the helpers do not validate priority, traffic class, priority group, or total bandwidth percentages.
- Rate-limit conversion truncates values above the 100M-unit range by dividing by 10 for 1G units.
- VPP set relies on callers to honor the available VPP total and no-open-QP constraints documented in the header.
- Vport QoS enable encoding and decoding are asymmetric-looking: set writes bit 31, while get tests low five bits. This mirrors observed code but is a sensitive firmware-contract detail.
- Mailbox contexts are not explicitly zeroed in these helpers; correctness depends on mailbox allocation behavior or firmware ignoring reserved fields.

## Test/Build Signals

Build coverage should include `CONFIG_MLX4_CORE` with QoS-related symbols and users of the exported APIs. Runtime validation includes successful firmware command returns, correct priority-to-TC mapping, ETS bandwidth distribution and rate limiting observed on traffic classes, VPP query/set round trips, per-vport QoS query/set behavior, and graceful errors on firmware without the required capability bits.
