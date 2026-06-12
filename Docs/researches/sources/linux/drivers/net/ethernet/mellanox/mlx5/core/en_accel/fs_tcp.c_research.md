# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/fs_tcp.c

## Purpose

This file builds accelerated TCP RX flow-steering tables used by mlx5e kTLS RX. It inserts per-socket rules that steer matching TCP flows to a specific TIR and rewires the TTC defaults so IPv4 and IPv6 TCP traffic first passes through the acceleration tables.

## Important APIs/Data Structures

- `enum accel_fs_tcp_type` distinguishes IPv4 TCP and IPv6 TCP acceleration tables.
- `struct mlx5e_accel_fs_tcp` stores one `mlx5e_flow_table` and default rule per TCP type.
- `mlx5e_accel_fs_tcp_create` and `mlx5e_accel_fs_tcp_destroy` allocate, enable, disable, and release the acceleration tables.
- `mlx5e_accel_fs_add_sk` creates a per-socket flow rule matching address pair and TCP ports, with optional flow tag, and steering to a TIR.
- `mlx5e_accel_fs_del_sk` deletes a socket rule.

## Control Flow

Creation checks hardware support for outer IP version matching, allocates the acceleration state, creates IPv4 and IPv6 tables, creates groups for exact TCP socket matches plus default fallback, adds default rules back to the TTC destinations, and modifies TTC entries to forward TCP traffic into the acceleration tables. Per-socket add builds a flow spec from `struct sock`, handles IPv4-mapped IPv6 sockets as IPv4, matches reversed source/destination perspective for RX, and installs a TIR destination rule. Destruction disables TTC forwarding to acceleration tables, deletes default rules, destroys tables, and clears the flow-steering pointer.

## Dependencies

The file depends on mlx5 flow steering APIs, TTC helpers, `fs_core.h`, socket address fields from IPv4/IPv6 networking, and `en_accel/fs_tcp.h`. IPv6 matching is conditionally compiled with `CONFIG_IPV6`.

## Integration Points

kTLS RX uses these tables to steer decrypted or tracked TCP sockets to dedicated receive queues/TIRs. The feature is enabled from kTLS RX initialization and feature toggling, and the per-socket rules are used by kTLS RX connection setup.

## Risks

TTC forwarding must be restored on disable or normal TCP RX steering breaks. The socket match direction is easy to invert because RX rules match remote source to local destination. IPv6-mapped IPv4 handling must stay consistent with socket family semantics. Group sizes allocate a large exact-match region plus one default entry; incorrect sizing can fail flow group creation.

## Test/Build Signals

Build coverage requires mlx5 flow steering and kTLS config. Runtime signals include creation of two acceleration tables, TTC destination updates, successful per-socket rule add/delete for IPv4, IPv6, and IPv4-mapped IPv6 sockets, and fallback to default TTC destinations for unmatched TCP.
