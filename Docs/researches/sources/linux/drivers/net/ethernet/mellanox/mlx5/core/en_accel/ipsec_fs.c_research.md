# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_fs.c

## Purpose

This file implements mlx5e IPsec flow steering for RX, TX, policies, packet-offload status checks, counters, tunnel/transport reformat actions, and eswitch or MPV integration. It translates SA and policy attributes into hardware flow tables, match specs, modify-header actions, packet reformat objects, and miss/default destinations.

## Important APIs/Data Structures

- `struct mlx5e_ipsec_rx`, `struct mlx5e_ipsec_tx`, `struct mlx5e_ipsec_fc`, and `struct mlx5e_ipsec_status_checks` organize RX/TX flow tables, counters, misses, and status rules.
- Public APIs include `mlx5e_accel_ipsec_fs_init`, `mlx5e_accel_ipsec_fs_cleanup`, `mlx5e_accel_ipsec_fs_add_rule`, `mlx5e_accel_ipsec_fs_del_rule`, `mlx5e_accel_ipsec_fs_add_pol`, `mlx5e_accel_ipsec_fs_del_pol`, `mlx5e_accel_ipsec_fs_modify`, `mlx5e_ipsec_fs_tunnel_allowed`, and `mlx5e_accel_ipsec_fs_read_stats`.
- Helper families create RX status tables, SA selector tables, policy chains, TX counters, packet reformat objects, and modify headers.
- Match setup helpers include address, ESP, SPI, fragment, register, reqid, and upper-protocol fields.

## Control Flow

Initialization creates counters, blocks conflicting TC offload where needed, sets up RX and TX table contexts, and handles optional RoCE/IPsec MPV support. Adding an SA chooses RX or TX handling from the SA direction, obtains or creates the needed family/type flow tables, builds match/action objects, inserts the flow rule, and records rule handles and counters in the SA entry. Policy add similarly obtains policy tables by priority, creates policy rules, and links misses/default destinations. Deletion tears down rules, packet reformats, modify headers, and table references. Cleanup disables MPV events, releases flow tables and counters, and unblocks offload.

## Dependencies

The file depends on mlx5 flow steering namespaces, FS chains, TTC tables, packet reformat and modify-header APIs, flow counters, eswitch IPsec helpers, RoCE IPsec FS support, and the shared IPsec structures from `ipsec.h`.

## Integration Points

The XFRM control plane calls this file when states and policies are added, modified, or removed. RX/TX data paths depend on the metadata and SA object IDs written by these rules. Stats code reads hardware counters through `mlx5e_accel_ipsec_fs_read_stats`, and eswitch/MPV code uses event helpers to coordinate uplink and slave devices.

## Risks

This is a high-risk file because it owns many hardware resources with nested dependencies and reference counts. Flow table priority and namespace choices decide whether IPsec coexists with TTC, policy chains, TC, eswitch, and RoCE traffic. Packet reformat type must match transport, tunnel, and ESP-in-UDP mode exactly. Counter and miss-rule cleanup must be complete on every failed add path.

## Test/Build Signals

Build coverage requires IPsec flow steering, and eswitch paths add conditional coverage. Runtime signals include successful SA and policy rule insertion for IPv4/IPv6, transport/tunnel, RX/TX, counter increments, drop counters for auth/replay/trailer/status failures, policy priority behavior, and clean flow-table cleanup after state deletion.
