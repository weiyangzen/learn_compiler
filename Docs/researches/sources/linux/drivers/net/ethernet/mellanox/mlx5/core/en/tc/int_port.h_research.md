# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/int_port.h

## Purpose
Declares the TC internal-port API used to steer traffic to or from software/internal netdevs.

## Important APIs and Data Structures
Defines opaque `struct mlx5e_tc_int_port` and `struct mlx5e_tc_int_port_priv`, plus `enum mlx5e_tc_int_port_type` for ingress and egress. Declares support, init/cleanup, get/put, metadata, metadata-for-match, and flow-source helpers. Provides stubs when the feature is disabled.

## Control Flow
The header establishes lifecycle expectations: initialize private state, get referenced internal ports for offloaded flows, use metadata in actions/matches, put ports when flows are removed, and cleanup private state.

## Dependencies
Includes `en.h` and references mlx5 eswitch/private driver structures.

## Integration Points
Used by TC action parsing and representor RX setup. Stub variants let callers compile when internal-port offload support is not enabled.

## Risks
Callers must not dereference opaque ports after put. Feature-disabled stubs return neutral values, so higher-level code must avoid assuming real offload support.

## Test/Build Signals
Compile-time signals include both enabled and disabled configurations. Runtime signals are correct internal-port metadata and flow-source values in OVS offloads.
